<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { resolveEventImageUrl } from '../../utils/image'

interface PollOption {
  id: number
  label: string
  description: string | null
  image_url: string | null
  votes_count: number
  percentage: number
}

interface PollQuestion {
  id: number
  question: string
  description: string | null
  has_option_images: boolean
  total_votes: number
  has_voted: boolean
  voted_option_id: number | null
  winners: PollOption[]
  options: PollOption[]
}

interface CommunityPoll {
  id: number
  tag: string
  question: string
  description: string | null
  closing_label: string | null
  closes_at: string | null
  total_votes: number
  has_voted: boolean
  voted_option_id: number | null
  requires_registration: boolean
  is_multi_question: boolean
  questions_count: number
  has_option_images: boolean
  banner_image_url: string | null
  is_open: boolean
  show_results: boolean
  mode: 'voting' | 'registration' | 'results' | string
  questions: PollQuestion[]
  options: PollOption[]
}

interface RegistrationState {
  document: string
  name: string
  email: string
  phone: string
  birth_date: string
  accepted_terms: boolean
  isLookingUp: boolean
  lookupDone: boolean
  exists: boolean
  alreadyRegistered: boolean
  alreadyVotedOptionId: number | null
  missingFields: string[]
  lookupError: string
}

const VOTER_TOKEN_KEY = 'rcc_voter_token'

const polls = ref<CommunityPoll[]>([])
const isLoading = ref(true)
const hasError = ref(false)

// Per-poll UI state
const draftSelection = ref<Record<number, number>>({})
const draftQuestionSelection = ref<Record<number, number>>({})
const activeQuestionIdx = ref<Record<number, number>>({})
const submittingPollId = ref<number | null>(null)
const submittingQuestionId = ref<number | null>(null)
const pollFeedback = ref<Record<number, { type: 'error' | 'info'; message: string }>>({})
const regStates = ref<Record<number, RegistrationState>>({})

const createDefaultRegState = (): RegistrationState => ({
  document: '',
  name: '',
  email: '',
  phone: '',
  birth_date: '',
  accepted_terms: false,
  isLookingUp: false,
  lookupDone: false,
  exists: false,
  alreadyRegistered: false,
  alreadyVotedOptionId: null,
  missingFields: [],
  lookupError: ''
})

const getRegState = (pollId: number): RegistrationState => {
  if (!regStates.value[pollId]) {
    regStates.value[pollId] = createDefaultRegState()
  }
  return regStates.value[pollId]!
}

const openTermsModal = () => {
  window.dispatchEvent(new CustomEvent('open-terms-modal'))
}

const readVoterTokenCookie = (): string => {
  try {
    if (typeof document === 'undefined' || !document.cookie) return ''
    const prefix = `${VOTER_TOKEN_KEY}=`
    const parts = document.cookie.split(';')
    for (const part of parts) {
      const trimmed = part.trim()
      if (trimmed.startsWith(prefix)) {
        return decodeURIComponent(trimmed.slice(prefix.length))
      }
    }
  } catch {
    // Ignore cookie read errors
  }
  return ''
}

const writeVoterTokenCookie = (token: string) => {
  try {
    if (typeof document === 'undefined') return
    const secure = window.location.protocol === 'https:' ? '; Secure' : ''
    document.cookie = `${VOTER_TOKEN_KEY}=${encodeURIComponent(token)}; path=/; SameSite=Lax; max-age=31536000${secure}`
  } catch {
    // Ignore cookie write errors
  }
}

const generateVoterToken = (): string => {
  try {
    if (typeof crypto !== 'undefined' && typeof crypto.randomUUID === 'function') {
      return crypto.randomUUID()
    }
  } catch {
    // Fall through to RFC4122 v4 fallback for older mobile browsers (e.g. iOS < 15.4)
  }

  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, (c) => {
    const r = (Math.random() * 16) | 0
    const v = c === 'x' ? r : (r & 0x3) | 0x8
    return v.toString(16)
  })
}

const getOrCreateVoterToken = (): string => {
  let token = ''

  // 1. Read from localStorage first
  try {
    token = localStorage.getItem(VOTER_TOKEN_KEY) || ''
  } catch {
    token = ''
  }

  // 2. Fallback to persistent 1-year cookie
  if (!token) {
    token = readVoterTokenCookie()
  }

  // 3. Generate a new token only if missing from both storages
  if (!token) {
    token = generateVoterToken()
  }

  // 4. Synchronize back to both localStorage and cookie
  try {
    localStorage.setItem(VOTER_TOKEN_KEY, token)
  } catch {
    // Ignore localStorage quota/privacy mode errors
  }
  writeVoterTokenCookie(token)

  return token
}

const getWebGlRenderer = (): string => {
  try {
    const canvas = document.createElement('canvas')
    const gl =
      (canvas.getContext('webgl') || canvas.getContext('experimental-webgl')) as WebGLRenderingContext | null
    if (!gl) return ''
    const debugInfo = gl.getExtension('WEBGL_debug_renderer_info')
    if (debugInfo) {
      const vendor = String(gl.getParameter(debugInfo.UNMASKED_VENDOR_WEBGL) || '')
      const renderer = String(gl.getParameter(debugInfo.UNMASKED_RENDERER_WEBGL) || '')
      return `${vendor}|${renderer}`.trim()
    }
    return String(gl.getParameter(gl.RENDERER) || '')
  } catch {
    return ''
  }
}

const hashStringHex = (input: string): string => {
  let h1 = 0xdeadbeef ^ input.length
  let h2 = 0x41c6ce57 ^ input.length
  for (let i = 0; i < input.length; i++) {
    const ch = input.charCodeAt(i)
    h1 = Math.imul(h1 ^ ch, 2654435761)
    h2 = Math.imul(h2 ^ ch, 1597334677)
  }
  h1 = Math.imul(h1 ^ (h1 >>> 16), 2246822507) ^ Math.imul(h2 ^ (h2 >>> 13), 3266489909)
  h2 = Math.imul(h2 ^ (h2 >>> 16), 2246822507) ^ Math.imul(h1 ^ (h1 >>> 13), 3266489909)
  return `hw-${(h2 >>> 0).toString(16).padStart(8, '0')}${(h1 >>> 0).toString(16).padStart(8, '0')}`
}

// Browser-independent hardware fingerprint (stays identical across WhatsApp WebView, Chrome & Incognito on the same device)
const getHardwareFingerprint = (): string => {
  try {
    const sw = typeof window !== 'undefined' && window.screen ? window.screen.width : 0
    const sh = typeof window !== 'undefined' && window.screen ? window.screen.height : 0
    const normalizedScreen = `${Math.min(sw, sh)}x${Math.max(sw, sh)}`
    const dpr = typeof window !== 'undefined' ? Number(window.devicePixelRatio || 1).toFixed(2) : '1'
    const depth = typeof window !== 'undefined' && window.screen ? window.screen.colorDepth || 0 : 0
    const cores = navigator.hardwareConcurrency || 0
    const memory = (navigator as any).deviceMemory || 0
    const touch = navigator.maxTouchPoints || 0
    const tz = Intl.DateTimeFormat().resolvedOptions().timeZone || ''
    const lang = (navigator.language || '').split('-')[0] || ''
    const gpu = getWebGlRenderer()

    const raw = [normalizedScreen, dpr, depth, cores, memory, touch, tz, lang, gpu].join('|')
    return hashStringHex(raw)
  } catch {
    return ''
  }
}

const getBrowserFingerprint = (): string => {
  try {
    const ua = navigator.userAgent || ''
    const lang = navigator.language || ''
    const tz = Intl.DateTimeFormat().resolvedOptions().timeZone || ''
    const screenSize =
      typeof window !== 'undefined' && window.screen
        ? `${window.screen.width}x${window.screen.height}`
        : ''
    return `${ua}|${lang}|${tz}|${screenSize}`
  } catch {
    return ''
  }
}

const voterToken = ref('')
const voterFingerprint = ref('')
const deviceFingerprint = ref('')
const brokenOptionPhotos = ref<Record<number, boolean>>({})
const brokenBanners = ref<Record<number, boolean>>({})

const getPollBanner = (poll: CommunityPoll): string => {
  if (brokenBanners.value[poll.id] || !poll.banner_image_url) return ''
  return resolveEventImageUrl(poll.banner_image_url)
}

const markBannerBroken = (pollId: number) => {
  brokenBanners.value = { ...brokenBanners.value, [pollId]: true }
}

const getOptionPhoto = (option: PollOption): string => {
  if (brokenOptionPhotos.value[option.id] || !option.image_url) return ''
  return resolveEventImageUrl(option.image_url)
}

const markOptionPhotoBroken = (optionId: number) => {
  brokenOptionPhotos.value = { ...brokenOptionPhotos.value, [optionId]: true }
}

const getOptionInitials = (label: string): string => {
  const words = label.trim().split(/\s+/).filter(Boolean)
  if (words.length === 0) return 'RC'
  if (words.length === 1) return words[0]!.slice(0, 2).toUpperCase()
  return `${words[0]![0] ?? ''}${words[1]![0] ?? ''}`.toUpperCase()
}

const mapOption = (opt: any): PollOption => ({
  id: opt.id,
  label: opt.label || '',
  description: opt.description || null,
  image_url: opt.image_url || null,
  votes_count: Number(opt.votes_count ?? 0),
  percentage: Number(opt.percentage ?? 0)
})

const mapQuestion = (q: any): PollQuestion => {
  const opts: PollOption[] = Array.isArray(q.options) ? q.options.map(mapOption) : []
  const winners: PollOption[] = Array.isArray(q.winners) ? q.winners.map(mapOption) : []
  return {
    id: q.id,
    question: q.question || '',
    description: q.description || null,
    has_option_images: Boolean(q.has_option_images) || opts.some((o) => Boolean(o.image_url)),
    total_votes: Number(q.total_votes ?? 0),
    has_voted: Boolean(q.has_voted),
    voted_option_id: q.voted_option_id ?? null,
    winners,
    options: opts
  }
}

const mapPoll = (raw: any): CommunityPoll => {
  const mappedOptions: PollOption[] = Array.isArray(raw.options) ? raw.options.map(mapOption) : []
  const mappedQuestions: PollQuestion[] = Array.isArray(raw.questions)
    ? raw.questions.map(mapQuestion)
    : []
  const isMulti = Boolean(raw.is_multi_question) || mappedQuestions.length > 1
  const showResults = Boolean(raw.show_results) || raw.mode === 'results'

  return {
    id: raw.id,
    tag: raw.tag || 'Comunidad',
    question: raw.question || '',
    description: raw.description || null,
    closing_label: raw.closing_label || null,
    closes_at: raw.closes_at || null,
    total_votes: Number(raw.total_votes ?? 0),
    has_voted: Boolean(raw.has_voted),
    voted_option_id: raw.voted_option_id ?? null,
    requires_registration: Boolean(raw.requires_registration),
    is_multi_question: isMulti,
    questions_count: Number(raw.questions_count ?? mappedQuestions.length),
    has_option_images:
      Boolean(raw.has_option_images) ||
      mappedOptions.some((o) => Boolean(o.image_url)) ||
      mappedQuestions.some((q) => q.has_option_images),
    banner_image_url: raw.banner_image_url || null,
    is_open: raw.is_open !== undefined ? Boolean(raw.is_open) : !showResults,
    show_results: showResults,
    mode: raw.mode || (showResults ? 'results' : raw.requires_registration ? 'registration' : 'voting'),
    questions: mappedQuestions,
    options: mappedOptions
  }
}

const fetchPolls = async (silent = false) => {
  if (!silent) {
    isLoading.value = true
  }
  hasError.value = false

  try {
    const url = `${import.meta.env.VITE_API_URL}configuration/polls`
    const key = import.meta.env.VITE_API_KEY

    if (!url || !key) {
      throw new Error('API config is missing')
    }

    const headers: Record<string, string> = {
      Accept: 'application/json',
      'X-API-KEY': key,
      'X-VOTER-TOKEN': voterToken.value
    }
    if (voterFingerprint.value) {
      headers['X-VOTER-FINGERPRINT'] = voterFingerprint.value
    }
    if (deviceFingerprint.value) {
      headers['X-DEVICE-FINGERPRINT'] = deviceFingerprint.value
    }

    const response = await fetch(url, {
      method: 'GET',
      headers
    })

    if (!response.ok) {
      throw new Error(`Failed to fetch polls (${response.status})`)
    }

    const resJson = await response.json()
    const rawList = Array.isArray(resJson) ? resJson : resJson.data || []
    polls.value = rawList.map(mapPoll)
    polls.value.forEach((p) => {
      if (p.requires_registration && !regStates.value[p.id]) {
        regStates.value[p.id] = createDefaultRegState()
      }
      if (p.is_multi_question && p.questions.length > 0 && activeQuestionIdx.value[p.id] === undefined) {
        const firstUnvoted = p.questions.findIndex((q) => !q.has_voted)
        activeQuestionIdx.value[p.id] = firstUnvoted >= 0 ? firstUnvoted : 0
      }
    })
    isLoading.value = false
  } catch (error) {
    console.error('Error fetching polls:', error)
    hasError.value = true
    if (!silent) {
      polls.value = []
      isLoading.value = false
    }
  }
}

onMounted(() => {
  voterToken.value = getOrCreateVoterToken()
  voterFingerprint.value = getBrowserFingerprint()
  deviceFingerprint.value = getHardwareFingerprint()
  fetchPolls()
})

const selectOption = (poll: CommunityPoll, optionId: number) => {
  if (poll.has_voted || submittingPollId.value === poll.id) return
  draftSelection.value = { ...draftSelection.value, [poll.id]: optionId }
  if (pollFeedback.value[poll.id]) {
    const next = { ...pollFeedback.value }
    delete next[poll.id]
    pollFeedback.value = next
  }
}

// Multi-question helpers
const getActiveQuestionIndex = (poll: CommunityPoll): number => {
  const idx = activeQuestionIdx.value[poll.id] ?? 0
  if (poll.questions.length === 0) return 0
  return Math.min(Math.max(0, idx), poll.questions.length - 1)
}

const getActiveQuestion = (poll: CommunityPoll): PollQuestion | null => {
  if (poll.questions.length === 0) return null
  return poll.questions[getActiveQuestionIndex(poll)] ?? null
}

const setActiveQuestion = (poll: CommunityPoll, index: number) => {
  if (index < 0 || index >= poll.questions.length) return
  activeQuestionIdx.value = { ...activeQuestionIdx.value, [poll.id]: index }
  if (pollFeedback.value[poll.id]) {
    const next = { ...pollFeedback.value }
    delete next[poll.id]
    pollFeedback.value = next
  }
}

const selectQuestionOption = (poll: CommunityPoll, question: PollQuestion, optionId: number) => {
  if (question.has_voted || submittingQuestionId.value === question.id) return
  draftQuestionSelection.value = { ...draftQuestionSelection.value, [question.id]: optionId }
  if (pollFeedback.value[poll.id]) {
    const next = { ...pollFeedback.value }
    delete next[poll.id]
    pollFeedback.value = next
  }
}

const getQuestionVotedOption = (question: PollQuestion): PollOption | null => {
  if (!question.voted_option_id) return null
  return question.options.find((o) => o.id === question.voted_option_id) || null
}

const getVotedQuestionsCount = (poll: CommunityPoll): number =>
  poll.questions.filter((q) => q.has_voted).length

const getSingleDistinctQuestion = (poll: CommunityPoll): PollQuestion | null => {
  if (poll.is_multi_question || poll.questions.length !== 1) return null
  const q = poll.questions[0]
  if (!q || !q.question.trim()) return null
  if (q.question.trim().toLowerCase() === poll.question.trim().toLowerCase()) return null
  return q
}

const isResultsMode = (poll: CommunityPoll): boolean =>
  Boolean(poll.show_results || poll.mode === 'results')

const getResultsQuestions = (poll: CommunityPoll): PollQuestion[] => {
  if (poll.questions.length > 0) return poll.questions
  if (poll.options.length === 0) return []
  const maxVotes = Math.max(...poll.options.map((o) => o.votes_count), 0)
  const inferredWinners = maxVotes > 0 ? poll.options.filter((o) => o.votes_count === maxVotes) : []
  return [
    {
      id: poll.id,
      question: poll.question,
      description: null,
      has_option_images: poll.has_option_images,
      total_votes: poll.total_votes,
      has_voted: poll.has_voted,
      voted_option_id: poll.voted_option_id,
      winners: inferredWinners,
      options: poll.options
    }
  ]
}

const getSortedOptions = (question: PollQuestion): PollOption[] =>
  [...question.options].sort((a, b) => b.votes_count - a.votes_count)

const isOptionWinner = (question: PollQuestion, optionId: number): boolean =>
  question.winners.some((w) => w.id === optionId)

const formatPercentage = (pct: number): string => {
  const num = Number(pct || 0)
  return Number.isInteger(num) ? `${num}%` : `${num.toFixed(1)}%`
}

const isAllQuestionsVoted = (poll: CommunityPoll): boolean =>
  poll.has_voted || (poll.questions.length > 0 && poll.questions.every((q) => q.has_voted))

const submitQuestionVote = async (poll: CommunityPoll, question: PollQuestion) => {
  if (question.has_voted || submittingQuestionId.value !== null) return
  const chosenId = draftQuestionSelection.value[question.id]
  if (!chosenId) return

  submittingQuestionId.value = question.id
  const nextFeedback = { ...pollFeedback.value }
  delete nextFeedback[poll.id]
  pollFeedback.value = nextFeedback

  try {
    const url = `${import.meta.env.VITE_API_URL}polls/${poll.id}/vote`
    const key = import.meta.env.VITE_API_KEY
    if (!url || !key) throw new Error('API config is missing')

    const response = await fetch(url, {
      method: 'POST',
      headers: {
        Accept: 'application/json',
        'Content-Type': 'application/json',
        'X-API-KEY': key
      },
      body: JSON.stringify({
        option_id: chosenId,
        voter_token: voterToken.value,
        fingerprint: voterFingerprint.value,
        hardware_fingerprint: deviceFingerprint.value
      })
    })

    let resJson: any = null
    try {
      resJson = await response.json()
    } catch {
      resJson = null
    }

    if (response.status === 201 || response.ok) {
      const updated = resJson?.data ? mapPoll(resJson.data) : null
      if (updated) {
        const idx = polls.value.findIndex((p) => p.id === poll.id)
        if (idx !== -1) {
          polls.value[idx] = updated
        }
        // Auto-advance smoothly to the next unvoted category if any remains
        const nextUnvoted = updated.questions.findIndex((q) => !q.has_voted)
        if (nextUnvoted >= 0) {
          activeQuestionIdx.value = { ...activeQuestionIdx.value, [poll.id]: nextUnvoted }
        }
      } else {
        await fetchPolls(true)
      }
      return
    }

    if (response.status === 409) {
      pollFeedback.value = {
        ...pollFeedback.value,
        [poll.id]: {
          type: 'info',
          message: resJson?.message || 'Ya registraste tu voto en esta categoría.'
        }
      }
      await fetchPolls(true)
      return
    }

    if (response.status === 422 || response.status === 429) {
      pollFeedback.value = {
        ...pollFeedback.value,
        [poll.id]: {
          type: 'error',
          message:
            resJson?.message ||
            (response.status === 429
              ? 'Demasiados intentos en poco tiempo. Espera un momento e inténtalo de nuevo.'
              : 'Esta categoría ya cerró o la opción no es válida.')
        }
      }
      return
    }

    throw new Error(resJson?.message || 'No se pudo registrar tu voto. Inténtalo de nuevo.')
  } catch (error: any) {
    console.error('Error submitting category vote:', error)
    pollFeedback.value = {
      ...pollFeedback.value,
      [poll.id]: {
        type: 'error',
        message: error.message || 'Error de conexión al registrar tu voto.'
      }
    }
  } finally {
    submittingQuestionId.value = null
  }
}

const getOptionById = (poll: CommunityPoll, optionId: number | null): PollOption | null => {
  if (!optionId) return null
  return poll.options.find((opt) => opt.id === optionId) || null
}

const getOptionLabelById = (poll: CommunityPoll, optionId: number | null): string | null =>
  getOptionById(poll, optionId)?.label || null

const getVotedOption = (poll: CommunityPoll): PollOption | null =>
  getOptionById(poll, poll.voted_option_id)

const getVotedOptionLabel = (poll: CommunityPoll): string | null =>
  getOptionLabelById(poll, poll.voted_option_id)

const handleDocumentInput = (pollId: number) => {
  const reg = getRegState(pollId)
  if (reg.lookupDone || reg.alreadyRegistered || reg.lookupError) {
    reg.lookupDone = false
    reg.exists = false
    reg.alreadyRegistered = false
    reg.alreadyVotedOptionId = null
    reg.missingFields = []
    reg.lookupError = ''
  }
}

const lookupAssistant = async (poll: CommunityPoll) => {
  const reg = getRegState(poll.id)
  const doc = reg.document.trim()
  if (!doc) {
    reg.lookupError = 'Ingresa tu número de documento para continuar.'
    return
  }

  reg.isLookingUp = true
  reg.lookupError = ''

  try {
    const url = `${import.meta.env.VITE_API_URL}polls/lookup-assistant?document=${encodeURIComponent(doc)}&poll_id=${poll.id}`
    const key = import.meta.env.VITE_API_KEY
    if (!url || !key) throw new Error('API config is missing')

    const response = await fetch(url, {
      method: 'GET',
      headers: {
        Accept: 'application/json',
        'X-API-KEY': key
      }
    })

    const resJson = await response.json()
    if (!response.ok) {
      throw new Error(resJson?.message || 'No se pudo consultar el documento.')
    }

    const data = resJson?.data ?? resJson
    reg.lookupDone = true
    reg.exists = Boolean(data?.exists)
    reg.alreadyRegistered = Boolean(data?.already_registered)
    reg.alreadyVotedOptionId = data?.voted_option_id ?? null

    if (reg.exists && data?.assistant) {
      reg.name = data.assistant.name || ''
      reg.email = data.assistant.email || ''
      reg.phone = data.assistant.phone || ''
      reg.birth_date = data.assistant.birth_date || ''
      reg.missingFields = Array.isArray(data.assistant.missing_fields)
        ? data.assistant.missing_fields
        : []
    } else {
      reg.name = ''
      reg.email = ''
      reg.phone = ''
      reg.birth_date = ''
      reg.missingFields = []
    }
  } catch (error: any) {
    console.error('Error looking up assistant:', error)
    reg.lookupError = error.message || 'Error al consultar tu documento. Inténtalo de nuevo.'
  } finally {
    reg.isLookingUp = false
  }
}

const isMissingField = (pollId: number, field: string): boolean => {
  const reg = getRegState(pollId)
  return reg.missingFields.includes(field)
}

const canSubmitRegistration = (poll: CommunityPoll): boolean => {
  const reg = getRegState(poll.id)
  if (poll.options.length > 0 && !draftSelection.value[poll.id]) return false
  if (submittingPollId.value === poll.id) return false
  if (!reg.lookupDone || reg.alreadyRegistered) return false
  return Boolean(
    reg.document.trim() &&
      reg.name.trim() &&
      reg.email.trim() &&
      reg.phone.trim() &&
      reg.accepted_terms
  )
}

const submitRegistration = async (poll: CommunityPoll) => {
  if (poll.has_voted || submittingPollId.value !== null) return
  const chosenId = draftSelection.value[poll.id] ?? null
  const reg = getRegState(poll.id)

  if (poll.options.length > 0 && !chosenId) {
    pollFeedback.value = {
      ...pollFeedback.value,
      [poll.id]: { type: 'error', message: 'Por favor selecciona una opción antes de confirmar.' }
    }
    return
  }

  if (!reg.document.trim() || !reg.name.trim() || !reg.email.trim() || !reg.phone.trim()) {
    pollFeedback.value = {
      ...pollFeedback.value,
      [poll.id]: {
        type: 'error',
        message: 'Documento, nombre completo, correo y teléfono son obligatorios.'
      }
    }
    return
  }

  if (!reg.accepted_terms) {
    pollFeedback.value = {
      ...pollFeedback.value,
      [poll.id]: {
        type: 'error',
        message: 'Debes aceptar los Términos, Condiciones y Política de Datos (Ley 1581 de 2012).'
      }
    }
    return
  }

  submittingPollId.value = poll.id
  const nextFeedback = { ...pollFeedback.value }
  delete nextFeedback[poll.id]
  pollFeedback.value = nextFeedback

  try {
    const url = `${import.meta.env.VITE_API_URL}polls/${poll.id}/register`
    const key = import.meta.env.VITE_API_KEY
    if (!url || !key) throw new Error('API config is missing')

    const payload: Record<string, any> = {
      document: reg.document.trim(),
      name: reg.name.trim(),
      email: reg.email.trim(),
      phone: reg.phone.trim(),
      birth_date: reg.birth_date || null,
      accepted_terms: true,
      terms_version: '2026-v1',
      voter_token: voterToken.value,
      fingerprint: voterFingerprint.value
    }

    if (chosenId) {
      payload.option_id = chosenId
    }

    const response = await fetch(url, {
      method: 'POST',
      headers: {
        Accept: 'application/json',
        'Content-Type': 'application/json',
        'X-API-KEY': key
      },
      body: JSON.stringify(payload)
    })

    let resJson: any = null
    try {
      resJson = await response.json()
    } catch {
      resJson = null
    }

    if (response.status === 201 || response.ok) {
      const idx = polls.value.findIndex((p) => p.id === poll.id)
      if (idx !== -1 && polls.value[idx]) {
        const updated = resJson?.data?.id ? mapPoll(resJson.data) : null
        polls.value[idx] = updated || {
          ...polls.value[idx],
          has_voted: true,
          voted_option_id: chosenId
        }
      }
      return
    }

    if (response.status === 409) {
      reg.alreadyRegistered = true
      pollFeedback.value = {
        ...pollFeedback.value,
        [poll.id]: {
          type: 'info',
          message: resJson?.message || 'Este documento ya se encuentra inscrito en esta actividad.'
        }
      }
      return
    }

    if (response.status === 422) {
      const errorMsgs = resJson?.errors
        ? Object.values(resJson.errors).flat().join(' ')
        : resJson?.message
      pollFeedback.value = {
        ...pollFeedback.value,
        [poll.id]: {
          type: 'error',
          message: errorMsgs || 'Revisa los datos ingresados e inténtalo de nuevo.'
        }
      }
      return
    }

    if (response.status === 429) {
      pollFeedback.value = {
        ...pollFeedback.value,
        [poll.id]: {
          type: 'error',
          message: 'Demasiados intentos en poco tiempo. Espera un momento e inténtalo de nuevo.'
        }
      }
      return
    }

    throw new Error(resJson?.message || 'No se pudo completar la inscripción. Inténtalo de nuevo.')
  } catch (error: any) {
    console.error('Error submitting poll registration:', error)
    pollFeedback.value = {
      ...pollFeedback.value,
      [poll.id]: {
        type: 'error',
        message: error.message || 'Error de conexión al registrar tu inscripción.'
      }
    }
  } finally {
    submittingPollId.value = null
  }
}

const submitVote = async (poll: CommunityPoll) => {
  if (poll.requires_registration) {
    await submitRegistration(poll)
    return
  }

  if (poll.has_voted || submittingPollId.value !== null) return
  const chosenId = draftSelection.value[poll.id]
  if (!chosenId) return

  submittingPollId.value = poll.id
  const nextFeedback = { ...pollFeedback.value }
  delete nextFeedback[poll.id]
  pollFeedback.value = nextFeedback

  try {
    const url = `${import.meta.env.VITE_API_URL}polls/${poll.id}/vote`
    const key = import.meta.env.VITE_API_KEY

    if (!url || !key) {
      throw new Error('API config is missing')
    }

    const response = await fetch(url, {
      method: 'POST',
      headers: {
        Accept: 'application/json',
        'Content-Type': 'application/json',
        'X-API-KEY': key
      },
      body: JSON.stringify({
        option_id: chosenId,
        voter_token: voterToken.value,
        fingerprint: voterFingerprint.value,
        hardware_fingerprint: deviceFingerprint.value
      })
    })

    let resJson: any = null
    try {
      resJson = await response.json()
    } catch {
      resJson = null
    }

    if (response.status === 201 || response.ok) {
      const updated = resJson?.data ? mapPoll(resJson.data) : null
      if (updated) {
        const idx = polls.value.findIndex((p) => p.id === poll.id)
        if (idx !== -1) {
          polls.value[idx] = updated
        }
      } else {
        await fetchPolls(true)
      }
      return
    }

    if (response.status === 409) {
      pollFeedback.value = {
        ...pollFeedback.value,
        [poll.id]: {
          type: 'info',
          message: resJson?.message || 'Ya registraste tu voto en esta encuesta.'
        }
      }
      const idx = polls.value.findIndex((p) => p.id === poll.id)
      if (idx !== -1 && polls.value[idx]) {
        polls.value[idx] = { ...polls.value[idx], has_voted: true }
      }
      await fetchPolls(true)
      return
    }

    if (response.status === 422) {
      pollFeedback.value = {
        ...pollFeedback.value,
        [poll.id]: {
          type: 'error',
          message: resJson?.message || 'Esta encuesta ya cerró o la opción no es válida.'
        }
      }
      return
    }

    if (response.status === 429) {
      pollFeedback.value = {
        ...pollFeedback.value,
        [poll.id]: {
          type: 'error',
          message: 'Demasiados intentos en poco tiempo. Espera un momento e inténtalo de nuevo.'
        }
      }
      return
    }

    throw new Error(resJson?.message || 'No se pudo registrar tu voto. Inténtalo de nuevo.')
  } catch (error: any) {
    console.error('Error submitting vote:', error)
    pollFeedback.value = {
      ...pollFeedback.value,
      [poll.id]: {
        type: 'error',
        message: error.message || 'Error de conexión al registrar tu voto.'
      }
    }
  } finally {
    submittingPollId.value = null
  }
}
</script>

<template>
  <section
    id="encuestas"
    class="bg-[#fcf9f8] px-3 sm:px-6 lg:px-12 pt-6 sm:pt-10 pb-16 relative z-20 font-jakarta scroll-mt-24"
  >
    <div class="max-w-7xl mx-auto">
      <div
        class="bg-[#eaf2f1] rounded-[1.75rem] sm:rounded-[2.5rem] p-3.5 sm:p-10 lg:p-12 border border-[#1b4d4f]/15 shadow-xl shadow-[#1b4d4f]/10"
      >
        <!-- Section Header -->
        <div
          class="flex flex-col md:flex-row md:items-end justify-between gap-4 pb-8 mb-8 border-b border-[#1b4d4f]/15"
        >
          <div>
            <div class="inline-flex items-center gap-2 text-[#007681] mb-2">
              <span class="material-symbols-outlined text-xl">how_to_vote</span>
              <span class="font-headline text-xs font-extrabold uppercase tracking-widest">
                Voz de la Comunidad • Participación Activa
              </span>
            </div>
            <h2
              class="font-headline text-2xl sm:text-4xl font-black text-[#1b4d4f] uppercase tracking-tight"
            >
              Encuestas <span class="text-[#d49e35]">Comunitarias</span>
            </h2>
            <p class="text-sm sm:text-base text-[#404848] mt-1.5 max-w-2xl">
              Tu opinión nos ayuda a discernir y preparar juntos los próximos espacios de fe,
              formación y fraternidad.
            </p>
          </div>

          <div
            class="inline-flex items-center gap-2 px-4 py-2 rounded-[9999px] bg-white border border-[#1b4d4f]/15 text-[#1b4d4f] font-headline text-[11px] font-extrabold uppercase tracking-wider shadow-sm self-start md:self-auto shrink-0"
          >
            <span class="material-symbols-outlined text-base text-[#d49e35]">verified_user</span>
            <span>Participación única por persona</span>
          </div>
        </div>

        <!-- Loading Skeletons -->
        <div v-if="isLoading" class="grid grid-cols-1 lg:grid-cols-2 gap-6 sm:gap-8 animate-pulse">
          <div
            v-for="n in 2"
            :key="n"
            class="bg-white rounded-3xl p-6 sm:p-8 border border-[#1b4d4f]/10 space-y-5"
          >
            <div class="flex justify-between">
              <div class="h-6 w-32 bg-[#1b4d4f]/10 rounded-[9999px]"></div>
              <div class="h-5 w-28 bg-[#1b4d4f]/10 rounded"></div>
            </div>
            <div class="h-7 w-5/6 bg-[#1b4d4f]/10 rounded-lg"></div>
            <div class="space-y-3">
              <div class="h-14 w-full bg-[#1b4d4f]/10 rounded-2xl"></div>
              <div class="h-14 w-full bg-[#1b4d4f]/10 rounded-2xl"></div>
              <div class="h-14 w-full bg-[#1b4d4f]/10 rounded-2xl"></div>
            </div>
          </div>
        </div>

        <!-- Error State -->
        <div
          v-else-if="hasError"
          class="bg-white rounded-3xl p-10 text-center border border-[#1b4d4f]/10 max-w-xl mx-auto space-y-4"
        >
          <span class="material-symbols-outlined text-5xl text-[#d49e35]">cloud_off</span>
          <h3 class="font-headline text-xl font-extrabold text-[#1b4d4f]">
            No pudimos cargar las encuestas
          </h3>
          <p class="text-sm text-[#404848]">
            Ocurrió un problema al consultar las encuestas activas. Inténtalo de nuevo.
          </p>
          <button
            type="button"
            @click="fetchPolls()"
            class="px-7 py-3 rounded-[9999px] bg-[#1b4d4f] hover:bg-[#007681] text-white font-headline text-xs font-extrabold uppercase tracking-wider smooth-transition cursor-pointer"
          >
            Reintentar
          </button>
        </div>

        <!-- Polls Grid -->
        <div
          v-else-if="polls.length > 0"
          :class="[
            'grid grid-cols-1 gap-6 sm:gap-8 items-start',
            polls.length === 1 && !polls[0]?.is_multi_question && !isResultsMode(polls[0]!)
              ? 'max-w-2xl mx-auto'
              : polls.length === 1 && (polls[0]?.is_multi_question || isResultsMode(polls[0]!))
                ? 'max-w-5xl mx-auto'
                : 'lg:grid-cols-2'
          ]"
        >
          <article
            v-for="(poll, pIdx) in polls"
            :key="poll.id"
            v-reveal="{ direction: 'up', delay: 60 + pIdx * 80 }"
            :class="[
              'bg-white rounded-3xl overflow-hidden shadow-md border flex flex-col justify-between',
              isResultsMode(poll) ? 'border-[#d49e35]/45 shadow-[#d49e35]/10' : 'border-[#1b4d4f]/10',
              (poll.is_multi_question || isResultsMode(poll)) && polls.length > 1 ? 'lg:col-span-2' : ''
            ]"
          >
            <!-- Optional Poll Banner (full width, uncropped, zero text overlay) -->
            <div
              v-if="getPollBanner(poll)"
              class="relative w-full aspect-[16/9] max-h-[300px] overflow-hidden bg-[#102e30] border-b border-[#1b4d4f]/10"
            >
              <!-- Soft blurred backdrop so non-16:9 banners blend naturally -->
              <img
                :src="getPollBanner(poll)"
                alt=""
                aria-hidden="true"
                class="pointer-events-none absolute inset-0 w-full h-full object-cover scale-110 blur-xl opacity-45"
              />
              <img
                :src="getPollBanner(poll)"
                :alt="poll.question"
                @error="markBannerBroken(poll.id)"
                class="relative z-10 w-full h-full object-contain"
              />
            </div>

            <div class="p-4 sm:p-8 flex-1 flex flex-col justify-between gap-5 sm:gap-6">
              <div class="space-y-4 sm:space-y-5">
              <!-- Poll Meta -->
              <div class="flex flex-wrap items-center justify-between gap-2">
                <div class="flex flex-wrap items-center gap-2">
                  <span
                    class="px-3.5 py-1 rounded-[9999px] bg-[#eaf2f1] text-[#007681] font-headline text-[11px] font-extrabold uppercase tracking-wider"
                  >
                    {{ poll.tag }}
                  </span>
                  <span
                    v-if="isResultsMode(poll)"
                    class="inline-flex items-center gap-1 px-3 py-1 rounded-[9999px] bg-[#d49e35] text-white font-headline text-[10px] font-extrabold uppercase tracking-wider shadow-sm"
                  >
                    <span class="material-symbols-outlined text-xs">emoji_events</span>
                    <span>Resultados Oficiales</span>
                  </span>
                  <span
                    v-else-if="poll.requires_registration"
                    class="inline-flex items-center gap-1 px-3 py-1 rounded-[9999px] bg-[#d49e35]/15 text-[#9a6e17] border border-[#d49e35]/35 font-headline text-[10px] font-extrabold uppercase tracking-wider"
                  >
                    <span class="material-symbols-outlined text-xs">assignment_ind</span>
                    <span>Con Inscripción</span>
                  </span>
                </div>
                <span
                  v-if="poll.closing_label"
                  class="text-xs font-semibold text-[#404848] flex items-center gap-1"
                >
                  <span class="material-symbols-outlined text-sm text-[#d49e35]">schedule</span>
                  {{ poll.closing_label }}
                </span>
              </div>

              <!-- Poll Question & Optional Intro Description -->
              <div class="space-y-2.5">
                <h3 class="font-headline text-xl sm:text-2xl font-extrabold text-[#1b4d4f] leading-snug">
                  {{ poll.question }}
                </h3>
                <p
                  v-if="poll.description"
                  class="text-sm sm:text-[15px] text-[#404848] leading-relaxed whitespace-pre-line"
                >
                  {{ poll.description }}
                </p>
              </div>

              <!-- ============================================================ -->
              <!-- OFFICIAL RESULTS / WINNERS SHOWCASE (mode === 'results')     -->
              <!-- ============================================================ -->
              <div v-if="isResultsMode(poll)" class="space-y-5">
                <div
                  :class="[
                    'grid grid-cols-1 gap-4 sm:gap-5 items-start',
                    getResultsQuestions(poll).length > 1 ? 'md:grid-cols-2' : ''
                  ]"
                >
                  <div
                    v-for="(q, qIdx) in getResultsQuestions(poll)"
                    :key="q.id"
                    class="rounded-2xl border border-[#1b4d4f]/12 bg-[#fcfdfd] p-4 sm:p-5 flex flex-col justify-start gap-4 shadow-sm"
                  >
                    <!-- Category Header -->
                    <div class="flex items-start justify-between gap-3">
                      <div class="min-w-0">
                        <span
                          v-if="getResultsQuestions(poll).length > 1"
                          class="inline-block font-headline text-[10px] font-extrabold uppercase tracking-widest text-[#d49e35]"
                        >
                          Categoría #{{ qIdx + 1 }}
                        </span>
                        <h4
                          v-if="
                            getResultsQuestions(poll).length > 1 ||
                            q.question.trim().toLowerCase() !== poll.question.trim().toLowerCase()
                          "
                          class="font-headline text-base sm:text-lg font-extrabold text-[#1b4d4f] leading-snug"
                        >
                          {{ q.question }}
                        </h4>
                        <p v-if="q.description" class="text-xs text-[#404848] mt-0.5 leading-relaxed">
                          {{ q.description }}
                        </p>
                      </div>
                      <span
                        class="shrink-0 inline-flex items-center gap-1 px-2.5 py-1 rounded-[9999px] bg-[#eaf2f1] text-[#1b4d4f] font-headline text-[10px] font-extrabold uppercase tracking-wider"
                      >
                        {{ q.total_votes }} {{ q.total_votes === 1 ? 'voto' : 'votos' }}
                      </span>
                    </div>

                    <!-- 🏆 Winner(s) Spotlight Banner (supports single winner or ties) -->
                    <div
                      v-if="q.winners.length > 0"
                      class="rounded-2xl bg-gradient-to-br from-[#1b4d4f] via-[#154042] to-[#0f2e30] text-white p-4 border border-[#d49e35]/50 shadow-md space-y-3"
                    >
                      <div class="flex items-center gap-1.5 text-[10px] font-headline font-extrabold uppercase tracking-[0.18em] text-[#f3d078]">
                        <span class="material-symbols-outlined text-sm text-[#f3d078]">emoji_events</span>
                        <span>
                          {{ q.winners.length > 1 ? 'Empate en 1er Lugar' : 'Ganador(a) Oficial' }}
                        </span>
                      </div>

                      <div class="space-y-3">
                        <div
                          v-for="winner in q.winners"
                          :key="winner.id"
                          class="flex items-center gap-3.5"
                        >
                          <div
                            class="w-16 h-16 sm:w-18 sm:h-18 rounded-[9999px] overflow-hidden ring-[3px] ring-[#f3d078] bg-[#0e2d2f] shrink-0 shadow-lg"
                          >
                            <img
                              v-if="getOptionPhoto(winner)"
                              :src="getOptionPhoto(winner)"
                              :alt="winner.label"
                              @error="markOptionPhotoBroken(winner.id)"
                              class="w-full h-full object-cover object-top"
                            />
                            <div
                              v-else
                              class="w-full h-full flex items-center justify-center font-headline font-black text-xl text-[#f3d078]"
                            >
                              {{ getOptionInitials(winner.label) }}
                            </div>
                          </div>

                          <div class="min-w-0 flex-1">
                            <div class="font-headline font-black text-base sm:text-lg text-white leading-tight">
                              🏆 {{ winner.label }}
                            </div>
                            <p
                              v-if="winner.description"
                              class="text-[11px] text-[#f3d078]/90 leading-snug mt-0.5 line-clamp-2"
                            >
                              {{ winner.description }}
                            </p>
                            <div class="mt-1.5 inline-flex items-center gap-2 text-xs font-headline font-extrabold text-[#f3d078]">
                              <span>{{ formatPercentage(winner.percentage) }}</span>
                              <span class="text-white/40">•</span>
                              <span class="text-white/85 font-semibold">
                                {{ winner.votes_count }} {{ winner.votes_count === 1 ? 'voto' : 'votos' }}
                              </span>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>

                    <!-- Full Final Standings with Percentage Bars -->
                    <div class="space-y-2.5 pt-1">
                      <div
                        v-for="opt in getSortedOptions(q)"
                        :key="opt.id"
                        class="space-y-1"
                      >
                        <div class="flex items-center justify-between gap-2 text-xs">
                          <div class="flex items-center gap-2 min-w-0">
                            <img
                              v-if="getOptionPhoto(opt)"
                              :src="getOptionPhoto(opt)"
                              :alt="opt.label"
                              @error="markOptionPhotoBroken(opt.id)"
                              class="w-7 h-7 rounded-[9999px] object-cover object-top shrink-0 border border-[#1b4d4f]/15"
                            />
                            <span
                              class="truncate"
                              :class="
                                isOptionWinner(q, opt.id)
                                  ? 'font-headline font-extrabold text-[#1b4d4f]'
                                  : 'font-semibold text-[#404848]'
                              "
                            >
                              {{ opt.label }}
                            </span>
                            <span
                              v-if="isOptionWinner(q, opt.id)"
                              class="material-symbols-outlined text-sm text-[#d49e35] shrink-0"
                            >
                              emoji_events
                            </span>
                          </div>
                          <div class="shrink-0 font-headline font-extrabold text-[11px] text-[#1b4d4f]">
                            {{ formatPercentage(opt.percentage) }}
                            <span class="font-normal text-[#707979]">({{ opt.votes_count }})</span>
                          </div>
                        </div>

                        <div class="w-full h-2 rounded-[9999px] bg-[#eaf2f1] overflow-hidden">
                          <div
                            class="h-full rounded-[9999px] transition-all duration-700"
                            :class="
                              isOptionWinner(q, opt.id)
                                ? 'bg-gradient-to-r from-[#d49e35] to-[#e8b84b]'
                                : 'bg-[#1b4d4f]/35'
                            "
                            :style="{ width: `${Math.min(100, Math.max(0, Number(opt.percentage || 0)))}%` }"
                          ></div>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- ============================================================ -->
              <!-- MULTI-CATEGORY POLL FLOW (e.g. «🏆 ¡Llegaron LOS MÁS 2026!») -->
              <!-- ============================================================ -->
              <div v-else-if="poll.is_multi_question && poll.questions.length > 0" class="space-y-5">
                <!-- Sequential Category Progress Bar (no manual skipping — strict order) -->
                <div class="rounded-2xl bg-[#f6f9f8] p-3.5 sm:p-4 border border-[#1b4d4f]/10 space-y-2.5">
                  <div class="flex items-center justify-between gap-2 text-[11px] sm:text-xs font-headline font-extrabold uppercase tracking-wider">
                    <span class="text-[#1b4d4f]">
                      {{
                        isAllQuestionsVoted(poll)
                          ? `Completado (${poll.questions.length} de ${poll.questions.length})`
                          : `Categoría ${getActiveQuestionIndex(poll) + 1} de ${poll.questions.length}`
                      }}
                    </span>
                    <span class="text-[#007681]">
                      {{ getVotedQuestionsCount(poll) }} / {{ poll.questions.length }} votadas
                    </span>
                  </div>

                  <!-- Visual Progress Track -->
                  <div class="w-full h-2.5 rounded-[9999px] bg-[#1b4d4f]/10 overflow-hidden">
                    <div
                      class="h-full rounded-[9999px] bg-gradient-to-r from-[#1b4d4f] to-[#d49e35] transition-all duration-500"
                      :style="{
                        width: `${Math.round((getVotedQuestionsCount(poll) / poll.questions.length) * 100)}%`
                      }"
                    ></div>
                  </div>
                </div>

                <!-- All Categories Completed Celebration Banner + Summary of Choices -->
                <div
                  v-if="isAllQuestionsVoted(poll)"
                  class="rounded-2xl bg-gradient-to-br from-[#eaf2f1] to-[#fcf8ee] p-5 sm:p-6 border border-[#d49e35]/35 space-y-4"
                >
                  <div class="text-center space-y-2">
                    <div
                      class="w-12 h-12 rounded-[9999px] bg-[#d49e35] text-white flex items-center justify-center mx-auto shadow-md"
                    >
                      <span class="material-symbols-outlined text-2xl">emoji_events</span>
                    </div>
                    <h4 class="font-headline font-extrabold text-lg sm:text-xl text-[#1b4d4f]">
                      ¡Completaste todas las categorías!
                    </h4>
                    <p class="text-xs sm:text-sm text-[#404848] max-w-lg mx-auto">
                      Gracias por participar en cada categoría. Aquí tienes el resumen de tus elecciones:
                    </p>
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
                    <div
                      v-for="(q, qIdx) in poll.questions"
                      :key="q.id"
                      class="flex items-center gap-3 p-3 rounded-xl bg-white/90 border border-[#1b4d4f]/10"
                    >
                      <img
                        v-if="getQuestionVotedOption(q) && getOptionPhoto(getQuestionVotedOption(q)!)"
                        :src="getOptionPhoto(getQuestionVotedOption(q)!)"
                        :alt="getQuestionVotedOption(q)!.label"
                        class="w-10 h-10 rounded-[9999px] object-cover object-top ring-2 ring-[#d49e35] shrink-0"
                      />
                      <div
                        v-else
                        class="w-10 h-10 rounded-[9999px] bg-[#1b4d4f] text-[#f3d078] flex items-center justify-center font-headline font-extrabold text-xs shrink-0"
                      >
                        #{{ qIdx + 1 }}
                      </div>
                      <div class="min-w-0">
                        <span class="block text-[10px] font-headline font-extrabold uppercase tracking-wider text-[#007681] truncate">
                          {{ q.question }}
                        </span>
                        <span class="block text-xs sm:text-sm font-bold text-[#1b4d4f] truncate">
                          {{ getQuestionVotedOption(q)?.label || 'Voto registrado' }}
                        </span>
                      </div>
                    </div>
                  </div>
                </div>

                <!-- Active Unvoted Category (Strict Sequential Order: vote to unlock next) -->
                <div
                  v-else-if="getActiveQuestion(poll)"
                  class="sm:rounded-2xl sm:border sm:border-[#1b4d4f]/12 bg-white sm:p-6 space-y-4 sm:space-y-5 sm:shadow-sm"
                >
                  <div class="space-y-1">
                    <span
                      class="inline-block font-headline text-[10px] font-extrabold uppercase tracking-widest text-[#d49e35]"
                    >
                      Categoría {{ getActiveQuestionIndex(poll) + 1 }}
                    </span>
                    <h4 class="font-headline text-lg sm:text-xl font-extrabold text-[#1b4d4f] leading-snug">
                      {{ getActiveQuestion(poll)!.question }}
                    </h4>
                    <p
                      v-if="getActiveQuestion(poll)!.description"
                      class="text-xs sm:text-sm text-[#404848] leading-relaxed"
                    >
                      {{ getActiveQuestion(poll)!.description }}
                    </p>
                  </div>

                  <!-- If this category is NOT yet voted -->
                  <template v-if="!getActiveQuestion(poll)!.has_voted">
                    <!-- Visual Photo Nominees: spacious horizontal rows on mobile (zero face overlap), portrait grid on sm+ -->
                    <div
                      v-if="getActiveQuestion(poll)!.has_option_images"
                      class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"
                    >
                      <button
                        v-for="option in getActiveQuestion(poll)!.options"
                        :key="option.id"
                        type="button"
                        :disabled="submittingQuestionId === getActiveQuestion(poll)!.id"
                        @click="selectQuestionOption(poll, getActiveQuestion(poll)!, option.id)"
                        :class="[
                          'group text-left rounded-2xl overflow-hidden border-2 smooth-transition flex flex-row sm:flex-col items-center sm:items-stretch p-2.5 sm:p-0 gap-3.5 sm:gap-0',
                          draftQuestionSelection[getActiveQuestion(poll)!.id] === option.id
                            ? 'border-[#d49e35] ring-2 ring-[#d49e35]/30 bg-[#fcf8ee] shadow-md sm:-translate-y-0.5 cursor-pointer'
                            : 'border-[#eaf2f1] bg-white hover:border-[#1b4d4f]/40 hover:shadow-sm cursor-pointer'
                        ]"
                      >
                        <!-- Nominee Portrait (80x80 crisp rounded square on mobile; full square on sm+) -->
                        <div
                          class="relative w-20 h-20 sm:w-full sm:h-auto sm:aspect-square rounded-xl sm:rounded-none shrink-0 overflow-hidden bg-[#eaf2f1]"
                        >
                          <img
                            v-if="getOptionPhoto(option)"
                            :src="getOptionPhoto(option)"
                            :alt="option.label"
                            @error="markOptionPhotoBroken(option.id)"
                            class="w-full h-full object-cover object-top group-hover:scale-105 smooth-transition"
                          />
                          <div
                            v-else
                            class="w-full h-full bg-gradient-to-br from-[#1b4d4f] to-[#007681] flex items-center justify-center font-headline font-black text-xl sm:text-3xl text-[#f3d078]"
                          >
                            {{ getOptionInitials(option.label) }}
                          </div>

                          <!-- Desktop/Tablet Corner Check Badge (hidden on mobile so it never covers faces) -->
                          <span
                            :class="[
                              'hidden sm:flex absolute top-2.5 right-2.5 w-6 h-6 rounded-[9999px] border-2 items-center justify-center smooth-transition shadow-md',
                              draftQuestionSelection[getActiveQuestion(poll)!.id] === option.id
                                ? 'bg-[#d49e35] border-white text-white scale-105'
                                : 'bg-black/25 border-white/80 text-transparent backdrop-blur-sm'
                            ]"
                          >
                            <span class="material-symbols-outlined text-sm font-bold">check</span>
                          </span>
                        </div>

                        <!-- Nominee Name & Subtitle -->
                        <div class="flex-1 min-w-0 sm:p-3.5 flex flex-col justify-center">
                          <span class="font-headline font-extrabold text-sm sm:text-[15px] text-[#1b4d4f] leading-snug">
                            {{ option.label }}
                          </span>
                          <span
                            v-if="option.description"
                            class="text-xs text-[#404848] leading-snug mt-0.5 line-clamp-2"
                          >
                            {{ option.description }}
                          </span>
                        </div>

                        <!-- Mobile Right-Side Clean Radio/Check Circle (never touches the photo) -->
                        <span
                          :class="[
                            'sm:hidden w-6 h-6 rounded-[9999px] border-2 flex items-center justify-center shrink-0 mr-1 smooth-transition',
                            draftQuestionSelection[getActiveQuestion(poll)!.id] === option.id
                              ? 'bg-[#d49e35] border-[#d49e35] text-white'
                              : 'border-[#1b4d4f]/30 bg-white text-transparent'
                          ]"
                        >
                          <span class="material-symbols-outlined text-sm font-bold">check</span>
                        </span>
                      </button>
                    </div>

                    <!-- Text-Only Options List -->
                    <div v-else class="space-y-2.5">
                      <button
                        v-for="option in getActiveQuestion(poll)!.options"
                        :key="option.id"
                        type="button"
                        :disabled="submittingQuestionId === getActiveQuestion(poll)!.id"
                        @click="selectQuestionOption(poll, getActiveQuestion(poll)!, option.id)"
                        :class="[
                          'w-full text-left rounded-2xl p-4 border-2 smooth-transition',
                          draftQuestionSelection[getActiveQuestion(poll)!.id] === option.id
                            ? 'border-[#1b4d4f] bg-[#eaf2f1]/70 shadow-sm cursor-pointer'
                            : 'border-[#eaf2f1] hover:border-[#1b4d4f]/40 hover:bg-[#f6f9f8] cursor-pointer'
                        ]"
                      >
                        <div class="flex items-start gap-3">
                          <span
                            :class="[
                              'mt-0.5 w-5 h-5 rounded-[9999px] border-2 flex items-center justify-center shrink-0 smooth-transition',
                              draftQuestionSelection[getActiveQuestion(poll)!.id] === option.id
                                ? 'border-[#1b4d4f] bg-[#1b4d4f] text-white'
                                : 'border-[#1b4d4f]/35 bg-white'
                            ]"
                          >
                            <span
                              v-if="draftQuestionSelection[getActiveQuestion(poll)!.id] === option.id"
                              class="material-symbols-outlined text-[13px] font-bold"
                            >
                              check
                            </span>
                          </span>
                          <div class="min-w-0">
                            <span class="block text-sm sm:text-base font-semibold text-[#1c2424]">
                              {{ option.label }}
                            </span>
                            <span v-if="option.description" class="block text-xs text-[#404848] mt-0.5">
                              {{ option.description }}
                            </span>
                          </div>
                        </div>
                      </button>
                    </div>
                  </template>

                  <!-- If this category IS already voted -->
                  <div
                    v-else
                    class="rounded-2xl bg-[#eaf2f1]/70 border border-[#1b4d4f]/15 p-5 text-center space-y-3"
                  >
                    <div class="inline-flex items-center gap-1.5 text-xs font-headline font-extrabold uppercase tracking-wider text-emerald-700">
                      <span class="material-symbols-outlined text-base">check_circle</span>
                      Voto registrado en esta categoría
                    </div>
                    <div
                      v-if="getQuestionVotedOption(getActiveQuestion(poll)!)"
                      class="flex justify-center"
                    >
                      <div
                        class="inline-flex items-center gap-2.5 px-4 py-2 rounded-[9999px] bg-white border border-[#1b4d4f]/15 text-xs sm:text-sm font-bold text-[#1b4d4f] shadow-sm"
                      >
                        <img
                          v-if="getOptionPhoto(getQuestionVotedOption(getActiveQuestion(poll)!)!)"
                          :src="getOptionPhoto(getQuestionVotedOption(getActiveQuestion(poll)!)!)"
                          :alt="getQuestionVotedOption(getActiveQuestion(poll)!)!.label"
                          class="w-8 h-8 rounded-[9999px] object-cover object-top ring-2 ring-[#d49e35] shrink-0"
                        />
                        <span>Tu elección: {{ getQuestionVotedOption(getActiveQuestion(poll)!)!.label }}</span>
                      </div>
                    </div>
                  </div>

                  <!-- Sequential Vote Action Bar (must vote to advance to next category) -->
                  <div class="pt-3.5 border-t border-[#eaf2f1] flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <span class="text-xs text-[#404848] font-medium flex items-center gap-1.5">
                      <span class="material-symbols-outlined text-base text-[#007681]">lock</span>
                      <span>Vota en esta categoría para avanzar a la siguiente.</span>
                    </span>

                    <button
                      v-if="!getActiveQuestion(poll)!.has_voted"
                      type="button"
                      :disabled="
                        !draftQuestionSelection[getActiveQuestion(poll)!.id] ||
                        submittingQuestionId === getActiveQuestion(poll)!.id
                      "
                      @click="submitQuestionVote(poll, getActiveQuestion(poll)!)"
                      :class="[
                        'w-full sm:w-auto px-7 py-3 rounded-[9999px] font-headline text-xs font-extrabold uppercase tracking-wider smooth-transition flex items-center justify-center gap-2',
                        draftQuestionSelection[getActiveQuestion(poll)!.id] &&
                        submittingQuestionId !== getActiveQuestion(poll)!.id
                          ? 'bg-[#d49e35] hover:bg-[#b88628] text-white shadow-md active:scale-95 cursor-pointer'
                          : 'bg-[#eaf2f1] text-[#1b4d4f]/40 cursor-not-allowed'
                      ]"
                    >
                      <span
                        v-if="submittingQuestionId === getActiveQuestion(poll)!.id"
                        class="w-4 h-4 border-2 border-[#1b4d4f]/30 border-t-[#1b4d4f] rounded-[9999px] animate-spin"
                      ></span>
                      <span>
                        {{
                          submittingQuestionId === getActiveQuestion(poll)!.id
                            ? 'Registrando...'
                            : getVotedQuestionsCount(poll) + 1 >= poll.questions.length
                              ? 'Votar y finalizar'
                              : 'Votar y continuar'
                        }}
                      </span>
                      <span
                        v-if="submittingQuestionId !== getActiveQuestion(poll)!.id"
                        class="material-symbols-outlined text-base"
                      >
                        {{
                          getVotedQuestionsCount(poll) + 1 >= poll.questions.length
                            ? 'check_circle'
                            : 'arrow_forward'
                        }}
                      </span>
                    </button>
                  </div>
                </div>
              </div>

              <!-- ============================================================ -->
              <!-- SINGLE-QUESTION / REGISTRATION POLL FLOW (100% preserved)    -->
              <!-- ============================================================ -->
              <!-- Voting / Registration Options (when not yet voted) -->
              <div v-else-if="!poll.has_voted" class="space-y-5">
                <!-- Category Sub-header when a campaign currently has 1 category distinct from the main title -->
                <div
                  v-if="getSingleDistinctQuestion(poll)"
                  class="rounded-2xl bg-[#f6f9f8] border border-[#1b4d4f]/12 px-4 py-3.5 space-y-1"
                >
                  <span
                    class="inline-block font-headline text-[10px] font-extrabold uppercase tracking-widest text-[#d49e35]"
                  >
                    Categoría
                  </span>
                  <h4 class="font-headline text-base sm:text-lg font-extrabold text-[#1b4d4f] leading-snug">
                    {{ getSingleDistinctQuestion(poll)!.question }}
                  </h4>
                  <p
                    v-if="getSingleDistinctQuestion(poll)!.description"
                    class="text-xs sm:text-sm text-[#404848] leading-relaxed"
                  >
                    {{ getSingleDistinctQuestion(poll)!.description }}
                  </p>
                </div>
                <!-- VISUAL NOMINEE CARDS GRID (when poll has option images) -->
                <div
                  v-if="poll.options.length > 0 && poll.has_option_images"
                  class="grid grid-cols-2 gap-3 sm:gap-4"
                >
                  <button
                    v-for="option in poll.options"
                    :key="option.id"
                    type="button"
                    :disabled="submittingPollId === poll.id"
                    @click="selectOption(poll, option.id)"
                    :class="[
                      'group text-left rounded-2xl overflow-hidden border-2 smooth-transition flex flex-col bg-white',
                      draftSelection[poll.id] === option.id
                        ? 'border-[#d49e35] ring-2 ring-[#d49e35]/30 shadow-md -translate-y-0.5 cursor-pointer'
                        : 'border-[#eaf2f1] hover:border-[#1b4d4f]/40 hover:shadow-sm cursor-pointer'
                    ]"
                  >
                    <!-- Nominee Portrait -->
                    <div class="relative aspect-square w-full overflow-hidden bg-[#eaf2f1]">
                      <img
                        v-if="getOptionPhoto(option)"
                        :src="getOptionPhoto(option)"
                        :alt="option.label"
                        @error="markOptionPhotoBroken(option.id)"
                        class="w-full h-full object-cover object-top group-hover:scale-105 smooth-transition"
                      />
                      <div
                        v-else
                        class="w-full h-full bg-gradient-to-br from-[#1b4d4f] to-[#007681] flex items-center justify-center font-headline font-black text-2xl sm:text-3xl text-[#f3d078]"
                      >
                        {{ getOptionInitials(option.label) }}
                      </div>

                      <!-- Selection Check Indicator -->
                      <span
                        :class="[
                          'absolute top-2.5 right-2.5 w-7 h-7 rounded-[9999px] border-2 flex items-center justify-center smooth-transition shadow-md',
                          draftSelection[poll.id] === option.id
                            ? 'bg-[#d49e35] border-white text-white scale-105'
                            : 'bg-black/30 border-white/80 text-transparent backdrop-blur-sm'
                        ]"
                      >
                        <span class="material-symbols-outlined text-base font-bold">check</span>
                      </span>
                    </div>

                    <!-- Nominee Name & Optional Subtitle -->
                    <div
                      class="p-3 sm:p-3.5 flex-1 flex flex-col justify-center"
                      :class="draftSelection[poll.id] === option.id ? 'bg-[#fcf8ee]' : 'bg-white'"
                    >
                      <span class="font-headline font-extrabold text-sm sm:text-base text-[#1b4d4f] leading-snug">
                        {{ option.label }}
                      </span>
                      <span
                        v-if="option.description"
                        class="text-[11px] sm:text-xs text-[#404848] leading-snug mt-0.5 line-clamp-2"
                      >
                        {{ option.description }}
                      </span>
                    </div>
                  </button>
                </div>

                <!-- STANDARD TEXT OPTIONS LIST (when poll has no option images) -->
                <div v-else-if="poll.options.length > 0" class="space-y-3">
                  <button
                    v-for="option in poll.options"
                    :key="option.id"
                    type="button"
                    :disabled="submittingPollId === poll.id"
                    @click="selectOption(poll, option.id)"
                    :class="[
                      'w-full text-left rounded-2xl p-4 border-2 smooth-transition',
                      draftSelection[poll.id] === option.id
                        ? 'border-[#1b4d4f] bg-[#eaf2f1]/70 shadow-sm cursor-pointer'
                        : 'border-[#eaf2f1] hover:border-[#1b4d4f]/40 hover:bg-[#f6f9f8] cursor-pointer'
                    ]"
                  >
                    <div class="flex items-start gap-3 min-w-0">
                      <span
                        :class="[
                          'mt-0.5 w-5 h-5 rounded-[9999px] border-2 flex items-center justify-center shrink-0 smooth-transition',
                          draftSelection[poll.id] === option.id
                            ? 'border-[#1b4d4f] bg-[#1b4d4f] text-white'
                            : 'border-[#1b4d4f]/35 bg-white'
                        ]"
                      >
                        <span
                          v-if="draftSelection[poll.id] === option.id"
                          class="material-symbols-outlined text-[13px] font-bold"
                        >
                          check
                        </span>
                      </span>

                      <div class="min-w-0">
                        <span class="block text-sm sm:text-base font-semibold text-[#1c2424] leading-snug">
                          {{ option.label }}
                        </span>
                        <span
                          v-if="option.description"
                          class="block text-xs text-[#404848] leading-snug mt-0.5"
                        >
                          {{ option.description }}
                        </span>
                      </div>
                    </div>
                  </button>
                </div>

                <!-- REGISTRATION FLOW (only when poll.requires_registration === true) -->
                <div
                  v-if="poll.requires_registration"
                  class="rounded-2xl bg-[#f6f9f8] border border-[#1b4d4f]/15 p-5 space-y-4"
                >
                  <div class="flex items-center gap-2 text-[#1b4d4f]">
                    <span class="material-symbols-outlined text-lg text-[#d49e35]">badge</span>
                    <span class="font-headline text-xs font-extrabold uppercase tracking-wider">
                      Datos de Inscripción
                    </span>
                  </div>

                  <!-- Step 1: Document Lookup -->
                  <div class="space-y-1.5">
                    <label
                      :for="`poll-doc-${poll.id}`"
                      class="block font-headline text-[11px] font-bold uppercase tracking-wider text-[#1b4d4f]"
                    >
                      Número de Documento <span class="text-[#ba1a1a]">*</span>
                    </label>
                    <div class="flex gap-2">
                      <input
                        :id="`poll-doc-${poll.id}`"
                        v-model="getRegState(poll.id).document"
                        @input="handleDocumentInput(poll.id)"
                        @keydown.enter.prevent="lookupAssistant(poll)"
                        type="text"
                        inputmode="numeric"
                        placeholder="Ej. 32509689"
                        class="flex-1 min-w-0 bg-white border border-[#1b4d4f]/20 focus:border-[#1b4d4f] rounded-xl px-3.5 py-2.5 text-sm text-[#1c2424] placeholder:text-[#707979] focus:outline-none smooth-transition"
                      />
                      <button
                        type="button"
                        @click="lookupAssistant(poll)"
                        :disabled="getRegState(poll.id).isLookingUp || !getRegState(poll.id).document.trim()"
                        class="px-4 py-2.5 rounded-xl bg-[#1b4d4f] hover:bg-[#007681] text-white font-headline text-[11px] font-extrabold uppercase tracking-wider smooth-transition cursor-pointer disabled:opacity-50 disabled:cursor-not-allowed flex items-center gap-1.5 shrink-0"
                      >
                        <span
                          v-if="getRegState(poll.id).isLookingUp"
                          class="w-3.5 h-3.5 border-2 border-white/30 border-t-white rounded-[9999px] animate-spin"
                        ></span>
                        <span v-else class="material-symbols-outlined text-sm">search</span>
                        <span>{{ getRegState(poll.id).isLookingUp ? 'Buscando' : 'Validar' }}</span>
                      </button>
                    </div>
                    <p
                      v-if="getRegState(poll.id).lookupError"
                      class="text-xs font-semibold text-[#ba1a1a] pt-1"
                    >
                      {{ getRegState(poll.id).lookupError }}
                    </p>
                  </div>

                  <!-- Already Registered Notice -->
                  <div
                    v-if="getRegState(poll.id).lookupDone && getRegState(poll.id).alreadyRegistered"
                    class="p-4 rounded-xl bg-[#eaf2f1] border border-[#007681]/30 text-[#1b4d4f] space-y-1.5"
                  >
                    <div class="flex items-center gap-2 font-headline text-xs font-extrabold uppercase tracking-wider text-[#007681]">
                      <span class="material-symbols-outlined text-base">check_circle</span>
                      <span>Documento ya registrado</span>
                    </div>
                    <p class="text-xs sm:text-sm text-[#323a3a]">
                      Ya confirmaste tu inscripción con este documento en esta actividad.
                      <template v-if="getOptionLabelById(poll, getRegState(poll.id).alreadyVotedOptionId)">
                        Opción elegida:
                        <strong>{{ getOptionLabelById(poll, getRegState(poll.id).alreadyVotedOptionId) }}</strong>.
                      </template>
                    </p>
                  </div>

                  <!-- Step 2: Assistant Fields (shown after lookup when not already registered) -->
                  <div
                    v-else-if="getRegState(poll.id).lookupDone"
                    class="space-y-3.5 pt-2 border-t border-[#1b4d4f]/10"
                  >
                    <!-- Lookup Status Banner -->
                    <div
                      v-if="getRegState(poll.id).exists"
                      class="p-3 rounded-xl bg-[#eaf2f1] border border-[#007681]/20 text-xs text-[#1b4d4f] flex items-start gap-2"
                    >
                      <span class="material-symbols-outlined text-base text-[#007681] shrink-0">
                        verified
                      </span>
                      <span>
                        <strong>¡Hola, {{ getRegState(poll.id).name || 'hermano(a)' }}!</strong>
                        Encontramos tu ficha. Verifica tus datos
                        <template v-if="getRegState(poll.id).missingFields.length > 0">
                          y completa los campos marcados en dorado.
                        </template>
                        <template v-else>para confirmar tu inscripción.</template>
                      </span>
                    </div>
                    <div
                      v-else
                      class="p-3 rounded-xl bg-[#d49e35]/10 border border-[#d49e35]/30 text-xs text-[#7a5510] flex items-start gap-2"
                    >
                      <span class="material-symbols-outlined text-base text-[#d49e35] shrink-0">
                        person_add
                      </span>
                      <span>
                        No encontramos este documento registrado aún. Completa tus datos para
                        inscribirte.
                      </span>
                    </div>

                    <!-- Name -->
                    <div class="space-y-1">
                      <label
                        :for="`poll-name-${poll.id}`"
                        class="flex items-center justify-between font-headline text-[11px] font-bold uppercase tracking-wider text-[#1b4d4f]"
                      >
                        <span>Nombre Completo <span class="text-[#ba1a1a]">*</span></span>
                        <span
                          v-if="isMissingField(poll.id, 'name')"
                          class="text-[10px] text-[#b58122] font-extrabold"
                        >
                          Por completar
                        </span>
                      </label>
                      <input
                        :id="`poll-name-${poll.id}`"
                        v-model="getRegState(poll.id).name"
                        type="text"
                        required
                        placeholder="Ej. María García"
                        :class="[
                          'w-full bg-white rounded-xl px-3.5 py-2.5 text-sm text-[#1c2424] placeholder:text-[#707979] focus:outline-none smooth-transition border',
                          isMissingField(poll.id, 'name') && !getRegState(poll.id).name.trim()
                            ? 'border-[#d49e35] ring-2 ring-[#d49e35]/20'
                            : 'border-[#1b4d4f]/20 focus:border-[#1b4d4f]'
                        ]"
                      />
                    </div>

                    <!-- Email & Phone -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                      <div class="space-y-1">
                        <label
                          :for="`poll-email-${poll.id}`"
                          class="flex items-center justify-between font-headline text-[11px] font-bold uppercase tracking-wider text-[#1b4d4f]"
                        >
                          <span>Correo <span class="text-[#ba1a1a]">*</span></span>
                          <span
                            v-if="isMissingField(poll.id, 'email')"
                            class="text-[10px] text-[#b58122] font-extrabold"
                          >
                            Por completar
                          </span>
                        </label>
                        <input
                          :id="`poll-email-${poll.id}`"
                          v-model="getRegState(poll.id).email"
                          type="email"
                          required
                          placeholder="correo@ejemplo.com"
                          :class="[
                            'w-full bg-white rounded-xl px-3.5 py-2.5 text-sm text-[#1c2424] placeholder:text-[#707979] focus:outline-none smooth-transition border',
                            isMissingField(poll.id, 'email') && !getRegState(poll.id).email.trim()
                              ? 'border-[#d49e35] ring-2 ring-[#d49e35]/20'
                              : 'border-[#1b4d4f]/20 focus:border-[#1b4d4f]'
                          ]"
                        />
                      </div>

                      <div class="space-y-1">
                        <label
                          :for="`poll-phone-${poll.id}`"
                          class="flex items-center justify-between font-headline text-[11px] font-bold uppercase tracking-wider text-[#1b4d4f]"
                        >
                          <span>Teléfono <span class="text-[#ba1a1a]">*</span></span>
                          <span
                            v-if="isMissingField(poll.id, 'phone')"
                            class="text-[10px] text-[#b58122] font-extrabold"
                          >
                            Por completar
                          </span>
                        </label>
                        <input
                          :id="`poll-phone-${poll.id}`"
                          v-model="getRegState(poll.id).phone"
                          type="tel"
                          required
                          placeholder="Ej. 3103748739"
                          :class="[
                            'w-full bg-white rounded-xl px-3.5 py-2.5 text-sm text-[#1c2424] placeholder:text-[#707979] focus:outline-none smooth-transition border',
                            isMissingField(poll.id, 'phone') && !getRegState(poll.id).phone.trim()
                              ? 'border-[#d49e35] ring-2 ring-[#d49e35]/20'
                              : 'border-[#1b4d4f]/20 focus:border-[#1b4d4f]'
                          ]"
                        />
                      </div>
                    </div>

                    <!-- Birth Date (Optional) -->
                    <div class="space-y-1">
                      <label
                        :for="`poll-birth-${poll.id}`"
                        class="flex items-center justify-between font-headline text-[11px] font-bold uppercase tracking-wider text-[#1b4d4f]"
                      >
                        <span>Fecha de Nacimiento (Opcional)</span>
                        <span
                          v-if="isMissingField(poll.id, 'birth_date')"
                          class="text-[10px] text-[#b58122] font-extrabold"
                        >
                          Por completar
                        </span>
                      </label>
                      <input
                        :id="`poll-birth-${poll.id}`"
                        v-model="getRegState(poll.id).birth_date"
                        type="date"
                        class="w-full bg-white border border-[#1b4d4f]/20 focus:border-[#1b4d4f] rounded-xl px-3.5 py-2.5 text-sm text-[#1c2424] focus:outline-none smooth-transition"
                      />
                    </div>

                    <!-- Mandatory Habeas Data Checkbox (Ley 1581 de 2012) -->
                    <label
                      class="flex items-start gap-2.5 p-3.5 rounded-xl bg-white border border-[#1b4d4f]/20 cursor-pointer select-none smooth-transition hover:border-[#1b4d4f]/40"
                    >
                      <input
                        v-model="getRegState(poll.id).accepted_terms"
                        type="checkbox"
                        class="mt-0.5 w-4 h-4 rounded border-[#1b4d4f]/40 text-[#1b4d4f] focus:ring-[#1b4d4f] cursor-pointer shrink-0 accent-[#1b4d4f]"
                      />
                      <span class="text-xs text-[#323a3a] leading-relaxed">
                        Autorizo el tratamiento de mis datos personales y acepto los
                        <button
                          type="button"
                          @click.stop.prevent="openTermsModal"
                          class="text-[#007681] hover:text-[#1b4d4f] font-bold underline underline-offset-2 cursor-pointer"
                        >
                          Términos, Condiciones y Política de Datos
                        </button>
                        (Ley 1581 de 2012). <span class="text-[#ba1a1a]">*</span>
                      </span>
                    </label>
                  </div>
                </div>
              </div>

              <!-- Thank-You Confirmation State (when voted/registered, without showing percentages) -->
              <div
                v-else
                class="rounded-2xl bg-[#eaf2f1]/70 border border-[#1b4d4f]/15 p-6 text-center space-y-3"
              >
                <div
                  class="w-14 h-14 rounded-[9999px] bg-[#1b4d4f] text-[#d49e35] flex items-center justify-center mx-auto shadow-sm"
                >
                  <span class="material-symbols-outlined text-3xl">check_circle</span>
                </div>
                <h4 class="font-headline text-lg sm:text-xl font-extrabold text-[#1b4d4f]">
                  {{ poll.requires_registration ? '¡Inscripción confirmada!' : '¡Gracias por tu voto!' }}
                </h4>
                <p class="text-sm text-[#404848] leading-relaxed max-w-md mx-auto">
                  {{
                    poll.requires_registration
                      ? 'Tus datos y confirmación de asistencia han sido registrados correctamente. ¡Te esperamos!'
                      : 'Tu respuesta ha sido registrada correctamente. Gracias por ayudarnos a construir juntos nuestra comunidad.'
                  }}
                </p>
                <div
                  v-if="getVotedOptionLabel(poll)"
                  class="inline-flex items-center gap-2.5 px-4 py-2 rounded-[9999px] bg-white border border-[#1b4d4f]/15 text-xs font-bold text-[#1b4d4f] shadow-sm"
                >
                  <img
                    v-if="getVotedOption(poll) && getOptionPhoto(getVotedOption(poll)!)"
                    :src="getOptionPhoto(getVotedOption(poll)!)"
                    :alt="getVotedOptionLabel(poll) || ''"
                    class="w-7 h-7 rounded-[9999px] object-cover object-top ring-2 ring-[#d49e35] shrink-0"
                  />
                  <span v-else class="w-2 h-2 rounded-[9999px] bg-[#d49e35] shrink-0"></span>
                  <span>Tu elección: {{ getVotedOptionLabel(poll) }}</span>
                </div>
              </div>

              <!-- Inline Feedback Alert (409 / 422 / 429 / network error) -->
              <transition name="fade">
                <div
                  v-if="pollFeedback[poll.id] && !poll.has_voted"
                  :class="[
                    'p-3.5 rounded-2xl text-xs font-semibold flex items-center gap-2 leading-snug',
                    pollFeedback[poll.id]?.type === 'info'
                      ? 'bg-[#eaf2f1] border border-[#1b4d4f]/15 text-[#1b4d4f]'
                      : 'bg-[#ba1a1a]/10 border border-[#ba1a1a]/20 text-[#ba1a1a]'
                  ]"
                >
                  <span class="material-symbols-outlined text-base shrink-0">
                    {{ pollFeedback[poll.id]?.type === 'info' ? 'info' : 'error' }}
                  </span>
                  <span>{{ pollFeedback[poll.id]?.message }}</span>
                </div>
              </transition>
            </div>

            <!-- Poll Footer Action -->
            <div
              v-if="isResultsMode(poll)"
              class="pt-4 border-t border-[#eaf2f1] flex items-center justify-center gap-2 text-xs font-headline font-extrabold uppercase tracking-wider text-[#9a6e17]"
            >
              <span class="material-symbols-outlined text-base text-[#d49e35]">emoji_events</span>
              <span>Votación finalizada · Resultados oficiales publicados</span>
            </div>

            <template v-else-if="!poll.is_multi_question">
              <div
                v-if="!poll.has_voted"
                class="pt-4 border-t border-[#eaf2f1] flex flex-col sm:flex-row sm:items-center justify-between gap-3"
              >
              <span class="text-xs text-[#404848] font-medium flex items-center gap-1.5">
                <span class="material-symbols-outlined text-base text-[#007681]">lock</span>
                {{
                  poll.requires_registration
                    ? 'Registro único por número de documento.'
                    : 'Solo puedes votar una vez en esta encuesta.'
                }}
              </span>

              <button
                type="button"
                :disabled="
                  poll.requires_registration
                    ? !canSubmitRegistration(poll)
                    : !draftSelection[poll.id] || submittingPollId === poll.id
                "
                @click="submitVote(poll)"
                :class="[
                  'px-7 py-3 rounded-[9999px] font-headline text-xs font-extrabold uppercase tracking-wider smooth-transition flex items-center justify-center gap-2',
                  (
                    poll.requires_registration
                      ? canSubmitRegistration(poll)
                      : Boolean(draftSelection[poll.id]) && submittingPollId !== poll.id
                  )
                    ? 'bg-[#d49e35] hover:bg-[#b88628] text-white shadow-md active:scale-95 cursor-pointer'
                    : 'bg-[#eaf2f1] text-[#1b4d4f]/40 cursor-not-allowed'
                ]"
              >
                <span
                  v-if="submittingPollId === poll.id"
                  class="w-4 h-4 border-2 border-[#1b4d4f]/30 border-t-[#1b4d4f] rounded-[9999px] animate-spin"
                ></span>
                <span>
                  {{
                    submittingPollId === poll.id
                      ? 'Registrando...'
                      : poll.requires_registration
                        ? 'Confirmar Inscripción'
                        : 'Registrar mi voto'
                  }}
                </span>
                <span v-if="submittingPollId !== poll.id" class="material-symbols-outlined text-base">
                  {{ poll.requires_registration ? 'how_to_reg' : 'how_to_vote' }}
                </span>
              </button>
            </div>

            <div
              v-else
              class="pt-4 border-t border-[#eaf2f1] flex items-center justify-center gap-2 text-xs font-bold text-[#007681]"
            >
              <span class="material-symbols-outlined text-base">verified</span>
              <span>
                {{
                  poll.requires_registration
                    ? 'Inscripción registrada correctamente'
                    : 'Voto único registrado en esta encuesta'
                }}
              </span>
            </div>
            </template>
            </div>
          </article>
        </div>

        <!-- Empty State (no active open polls) -->
        <div
          v-else
          class="bg-white rounded-3xl p-10 text-center border border-[#1b4d4f]/10 max-w-xl mx-auto space-y-2"
        >
          <span class="material-symbols-outlined text-4xl text-[#007681]">how_to_vote</span>
          <h3 class="font-headline text-xl font-extrabold text-[#1b4d4f]">
            Sin encuestas activas por el momento
          </h3>
          <p class="text-sm text-[#404848]">
            Pronto abriremos nuevas encuestas comunitarias para seguir construyendo juntos.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.category-pills-scroll {
  scrollbar-width: thin;
  scrollbar-color: rgba(27, 77, 79, 0.25) transparent;
}

.category-pills-scroll::-webkit-scrollbar {
  height: 4px;
}

.category-pills-scroll::-webkit-scrollbar-thumb {
  background: rgba(27, 77, 79, 0.25);
  border-radius: 9999px;
}
</style>
