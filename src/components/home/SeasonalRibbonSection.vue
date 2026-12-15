<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'
import { resolveEventImageUrl } from '../../utils/image'

interface SeasonalScene {
  enabled?: boolean
  before_image_url?: string | null
  after_image_url?: string | null
  action_label?: string | null
  revealed_message?: string | null
  effect?: 'golden_dawn' | 'dark_sky' | 'light_rays' | 'fire_pentecost' | 'starlight' | string | null
}

interface DailyStep {
  day_number: number
  title: string
  reflection?: string | null
  prayer?: string | null
}

interface TriviaQuestion {
  question: string
  options: string[]
  correct_index: number
  explanation?: string | null
}

interface SeasonalChallenge {
  text?: string | null
  button_label?: string | null
  participants_count?: number
}

interface SeasonalCta {
  label?: string | null
  url?: string | null
}

interface SeasonalHighlight {
  id: number
  title: string
  slug: string
  ribbon_text: string
  badge_label?: string | null
  subtitle?: string | null
  reflection?: string | null
  bible_verse?: string | null
  theme_color?: 'gold' | 'purple' | 'red' | 'teal' | 'blue' | string | null
  start_date?: string | null
  end_date?: string | null
  repeat_annually?: boolean
  current_day_number?: number | null
  current_step_day?: number | null
  days_remaining?: number | null
  scene?: SeasonalScene | null
  daily_steps?: DailyStep[] | null
  trivia?: TriviaQuestion[] | null
  challenge?: SeasonalChallenge | null
  cta?: SeasonalCta | null
}

const highlight = ref<SeasonalHighlight | null>(null)
const isModalOpen = ref(false)

// Block 1: Interactive Scene State
const isSceneRevealed = ref(false)

// Block 2: Daily Steps State
const activeStepIndex = ref(0)

// Block 3: Interactive Trivia State
const triviaIndex = ref(0)
const selectedOption = ref<number | null>(null)
const triviaScore = ref(0)
const triviaCompleted = ref(false)

// Block 4: Community Challenge State
const challengeCount = ref(0)
const hasJoinedChallenge = ref(false)
const isJoiningChallenge = ref(false)
const challengeFeedback = ref('')

// Theme palette map aligned with liturgical colors
interface LiturgicalTheme {
  ribbonBg: string
  ribbonBorder: string
  badgeBg: string
  badgeText: string
  accentText: string
  buttonBg: string
  modalHeader: string
  icon: string
}

const goldTheme: LiturgicalTheme = {
  ribbonBg: 'from-[#2d2107] via-[#4a3509] to-[#2d2107]',
  ribbonBorder: 'border-[#f3d078]/45',
  badgeBg: 'bg-[#f3d078] text-[#1f1604]',
  badgeText: 'text-[#f3d078]',
  accentText: 'text-[#d49e35]',
  buttonBg: 'bg-[#f3d078] hover:bg-[#ffe196] text-[#1f1604]',
  modalHeader: 'from-[#2b1f07] via-[#49340a] to-[#1f1605]',
  icon: 'auto_awesome'
}

const themeConfig = computed<LiturgicalTheme>(() => {
  const color = (highlight.value?.theme_color || 'gold').toLowerCase()
  const themes: Record<string, LiturgicalTheme> = {
    gold: goldTheme,
    purple: {
      ribbonBg: 'from-[#241338] via-[#3c1f5e] to-[#241338]',
      ribbonBorder: 'border-[#d2b3ff]/40',
      badgeBg: 'bg-[#d8b8ff] text-[#221036]',
      badgeText: 'text-[#e0c6ff]',
      accentText: 'text-[#6c3ba6]',
      buttonBg: 'bg-[#e0c6ff] hover:bg-white text-[#221036]',
      modalHeader: 'from-[#221036] via-[#3d1f60] to-[#1b0d2b]',
      icon: 'flare'
    },
    red: {
      ribbonBg: 'from-[#3a0d12] via-[#61161e] to-[#3a0d12]',
      ribbonBorder: 'border-[#ffb4a8]/40',
      badgeBg: 'bg-[#ffcf9e] text-[#3a0d12]',
      badgeText: 'text-[#ffd5b0]',
      accentText: 'text-[#9e1f2b]',
      buttonBg: 'bg-[#ffd5b0] hover:bg-white text-[#3a0d12]',
      modalHeader: 'from-[#380c11] via-[#5e151d] to-[#2a080c]',
      icon: 'local_fire_department'
    },
    blue: {
      ribbonBg: 'from-[#0c2340] via-[#153b6b] to-[#0c2340]',
      ribbonBorder: 'border-[#9ecbff]/40',
      badgeBg: 'bg-[#bfe0ff] text-[#0c2340]',
      badgeText: 'text-[#cce6ff]',
      accentText: 'text-[#1c4e8a]',
      buttonBg: 'bg-[#cce6ff] hover:bg-white text-[#0c2340]',
      modalHeader: 'from-[#0a1e38] via-[#163d6e] to-[#091a30]',
      icon: 'stars'
    },
    teal: {
      ribbonBg: 'from-[#0e2d2f] via-[#1b4d4f] to-[#0e2d2f]',
      ribbonBorder: 'border-[#f3d078]/40',
      badgeBg: 'bg-[#f3d078] text-[#0e2d2f]',
      badgeText: 'text-[#f3d078]',
      accentText: 'text-[#1b4d4f]',
      buttonBg: 'bg-[#f3d078] hover:bg-[#ffe196] text-[#0e2d2f]',
      modalHeader: 'from-[#0e2d2f] via-[#1b4d4f] to-[#0c2628]',
      icon: 'spa'
    }
  }
  return themes[color] ?? goldTheme
})

const ribbonIcon = computed(() => themeConfig.value.icon)

const hasScene = computed(() => {
  const s = highlight.value?.scene
  return Boolean(s && s.enabled && (s.before_image_url || s.after_image_url))
})

const sceneBeforeUrl = computed(() =>
  resolveEventImageUrl(highlight.value?.scene?.before_image_url || '')
)
const sceneAfterUrl = computed(() =>
  resolveEventImageUrl(highlight.value?.scene?.after_image_url || '')
)

const dailySteps = computed(() => highlight.value?.daily_steps || [])
const activeStep = computed(() => dailySteps.value[activeStepIndex.value] || null)

const triviaQuestions = computed(() => highlight.value?.trivia || [])
const currentTriviaQuestion = computed(() => triviaQuestions.value[triviaIndex.value] || null)

const hasChallenge = computed(() => Boolean(highlight.value?.challenge?.text))
const hasCta = computed(() =>
  Boolean(highlight.value?.cta?.label && highlight.value?.cta?.url)
)

const getChallengeStorageKey = (id: number) => {
  const today = new Date().toISOString().slice(0, 10)
  return `rcc_seasonal_challenge_${id}_${today}`
}

const syncHighlightState = (data: SeasonalHighlight) => {
  highlight.value = data
  isSceneRevealed.value = false

  // Pre-select current step day if available
  const steps = data.daily_steps || []
  if (steps.length > 0) {
    const targetDay = data.current_step_day ?? data.current_day_number ?? 1
    const foundIdx = steps.findIndex((s) => Number(s.day_number) === Number(targetDay))
    activeStepIndex.value = foundIdx >= 0 ? foundIdx : Math.min(Math.max(0, targetDay - 1), steps.length - 1)
  } else {
    activeStepIndex.value = 0
  }

  // Reset trivia
  triviaIndex.value = 0
  selectedOption.value = null
  triviaScore.value = 0
  triviaCompleted.value = false

  // Sync challenge count & local participation flag
  challengeCount.value = Number(data.challenge?.participants_count || 0)
  challengeFeedback.value = ''
  try {
    hasJoinedChallenge.value = Boolean(localStorage.getItem(getChallengeStorageKey(data.id)))
  } catch {
    hasJoinedChallenge.value = false
  }
}

const fetchSeasonalHighlight = async () => {
  try {
    const baseUrl = import.meta.env.VITE_API_URL
    const apiKey = import.meta.env.VITE_API_KEY
    if (!baseUrl || !apiKey) return

    // Allow optional ?seasonal_date=YYYY-MM-DD in URL for easy QA testing
    const params = new URLSearchParams(window.location.search)
    const testDate = params.get('seasonal_date')
    const query = testDate ? `?date=${encodeURIComponent(testDate)}` : ''

    const response = await fetch(`${baseUrl}configuration/seasonal-highlight/today${query}`, {
      headers: {
        Accept: 'application/json',
        'X-API-KEY': apiKey
      }
    })

    if (!response.ok) return
    const resJson = await response.json()
    if (resJson?.data && typeof resJson.data === 'object') {
      syncHighlightState(resJson.data as SeasonalHighlight)
    } else {
      highlight.value = null
    }
  } catch (err) {
    console.error('Error fetching seasonal highlight:', err)
  }
}

const openModal = () => {
  isModalOpen.value = true
}

const closeModal = () => {
  isModalOpen.value = false
}

const toggleScene = () => {
  isSceneRevealed.value = !isSceneRevealed.value
}

const selectTriviaOption = (idx: number) => {
  if (selectedOption.value !== null || !currentTriviaQuestion.value) return
  selectedOption.value = idx
  if (idx === currentTriviaQuestion.value.correct_index) {
    triviaScore.value += 1
  }
}

const nextTriviaQuestion = () => {
  if (triviaIndex.value + 1 < triviaQuestions.value.length) {
    triviaIndex.value += 1
    selectedOption.value = null
  } else {
    triviaCompleted.value = true
  }
}

const restartTrivia = () => {
  triviaIndex.value = 0
  selectedOption.value = null
  triviaScore.value = 0
  triviaCompleted.value = false
}

const joinChallenge = async () => {
  if (!highlight.value || hasJoinedChallenge.value || isJoiningChallenge.value) return
  isJoiningChallenge.value = true
  challengeFeedback.value = ''

  try {
    const baseUrl = import.meta.env.VITE_API_URL
    const apiKey = import.meta.env.VITE_API_KEY
    const response = await fetch(
      `${baseUrl}configuration/seasonal-highlight/${highlight.value.id}/join-challenge`,
      {
        method: 'POST',
        headers: {
          Accept: 'application/json',
          'Content-Type': 'application/json',
          'X-API-KEY': apiKey
        }
      }
    )

    const resJson = await response.json().catch(() => ({}))
    if (response.ok) {
      if (typeof resJson?.data?.participants_count === 'number') {
        challengeCount.value = resJson.data.participants_count
      } else {
        challengeCount.value += 1
      }
      hasJoinedChallenge.value = true
      challengeFeedback.value = '¡Gracias por sumarte! Caminamos unidos en este propósito.'
      try {
        localStorage.setItem(getChallengeStorageKey(highlight.value.id), '1')
      } catch {
        // Ignore storage errors
      }
    } else if (response.status === 429) {
      hasJoinedChallenge.value = true
      challengeFeedback.value = 'Ya registraste tu participación hoy. ¡Dios te bendiga!'
    } else {
      challengeFeedback.value = resJson?.message || 'No pudimos registrar tu participación ahora.'
    }
  } catch {
    challengeFeedback.value = 'Error de conexión. Inténtalo nuevamente.'
  } finally {
    isJoiningChallenge.value = false
  }
}

const handleCtaClick = () => {
  if (highlight.value?.cta?.url?.startsWith('#')) {
    closeModal()
  }
}

watch(isModalOpen, (open) => {
  document.body.style.overflow = open ? 'hidden' : ''
})

onMounted(() => {
  fetchSeasonalHighlight()
})
</script>

<template>
  <div v-if="highlight" class="font-jakarta">
    <!-- LIVING SEASONAL RIBBON STRIP -->
    <section
      class="relative overflow-hidden bg-gradient-to-r border-y py-3.5 sm:py-4 px-4 sm:px-6 lg:px-10 text-white"
      :class="[themeConfig.ribbonBg, themeConfig.ribbonBorder]"
    >
      <!-- Soft travelling shimmer accent -->
      <div aria-hidden="true" class="ribbon-shimmer pointer-events-none absolute inset-0"></div>

      <div class="relative z-10 max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-3">
        <!-- Left: Badge + Ribbon Copy -->
        <button
          type="button"
          @click="openModal"
          class="flex flex-wrap items-center justify-center sm:justify-start gap-2.5 sm:gap-3 text-center sm:text-left cursor-pointer group"
        >
          <span
            v-if="highlight.badge_label"
            class="inline-flex items-center gap-1.5 px-3 py-1 rounded-[9999px] font-headline text-[10px] sm:text-[11px] font-black uppercase tracking-widest shadow-sm shrink-0"
            :class="themeConfig.badgeBg"
          >
            <span class="material-symbols-outlined text-xs">{{ ribbonIcon }}</span>
            {{ highlight.badge_label }}
          </span>

          <span class="text-xs sm:text-sm md:text-base font-semibold text-white/95 group-hover:text-white leading-snug">
            {{ highlight.ribbon_text || highlight.title }}
          </span>

          <span
            v-if="highlight.current_day_number && dailySteps.length > 0"
            class="hidden md:inline-flex items-center px-2.5 py-0.5 rounded-[9999px] bg-white/12 border border-white/20 text-[10px] font-headline font-bold uppercase tracking-wider text-white/90"
          >
            Día {{ highlight.current_step_day || highlight.current_day_number }}
          </span>
        </button>

        <!-- Right: Interactive Action Button -->
        <button
          type="button"
          @click="openModal"
          class="shrink-0 inline-flex items-center gap-1.5 px-4 sm:px-5 py-2 rounded-[9999px] font-headline text-[11px] font-black uppercase tracking-widest shadow-md smooth-transition active:scale-95 cursor-pointer"
          :class="themeConfig.buttonBg"
        >
          <span>Vivir momento</span>
          <span class="material-symbols-outlined text-sm">arrow_forward</span>
        </button>
      </div>
    </section>

    <!-- INTERACTIVE SEASONAL EXPERIENCE MODAL -->
    <Teleport to="body">
      <transition name="modal-fade">
        <div
          v-if="isModalOpen"
          @click.self="closeModal"
          role="dialog"
          aria-modal="true"
          :aria-label="highlight.title"
          class="fixed inset-0 z-[90] bg-[#061416]/80 backdrop-blur-sm flex items-center justify-center p-3 sm:p-5 font-jakarta"
        >
          <div
            class="bg-[#fcf9f8] rounded-3xl shadow-2xl max-w-3xl w-full max-h-[92vh] overflow-hidden border border-white/15 flex flex-col relative"
          >
            <!-- Close Button -->
            <button
              type="button"
              @click="closeModal"
              aria-label="Cerrar"
              class="absolute top-3.5 right-3.5 z-30 w-9 h-9 rounded-[9999px] bg-black/35 hover:bg-black/55 text-white flex items-center justify-center smooth-transition cursor-pointer backdrop-blur-md"
            >
              <span class="material-symbols-outlined text-xl">close</span>
            </button>

            <!-- Themed Header -->
            <div
              class="bg-gradient-to-br text-white px-6 py-6 sm:px-8 sm:py-7 relative overflow-hidden shrink-0"
              :class="themeConfig.modalHeader"
            >
              <div
                aria-hidden="true"
                class="pointer-events-none absolute -right-12 -top-12 w-48 h-48 rounded-[9999px] bg-white/10 blur-3xl"
              ></div>

              <div class="relative z-10 pr-10 space-y-2">
                <div class="flex flex-wrap items-center gap-2">
                  <span
                    v-if="highlight.badge_label"
                    class="inline-flex items-center gap-1.5 px-3 py-1 rounded-[9999px] font-headline text-[10px] font-black uppercase tracking-widest"
                    :class="themeConfig.badgeBg"
                  >
                    <span class="material-symbols-outlined text-xs">{{ ribbonIcon }}</span>
                    {{ highlight.badge_label }}
                  </span>
                  <span
                    v-if="typeof highlight.days_remaining === 'number' && highlight.days_remaining > 0"
                    class="inline-flex items-center gap-1 px-3 py-1 rounded-[9999px] bg-white/12 border border-white/20 text-[10px] font-headline font-bold uppercase tracking-wider text-white/90"
                  >
                    <span class="material-symbols-outlined text-xs">schedule</span>
                    {{
                      highlight.days_remaining === 1
                        ? 'Último día'
                        : `Quedan ${highlight.days_remaining} días`
                    }}
                  </span>
                </div>

                <h2 class="font-headline text-2xl sm:text-3xl font-extrabold uppercase tracking-tight leading-tight">
                  {{ highlight.title }}
                </h2>

                <p v-if="highlight.subtitle" class="text-white/85 text-sm sm:text-base leading-relaxed">
                  {{ highlight.subtitle }}
                </p>

                <p
                  v-if="highlight.bible_verse"
                  class="text-xs sm:text-sm italic pt-1 leading-relaxed"
                  :class="themeConfig.badgeText"
                >
                  {{ highlight.bible_verse }}
                </p>
              </div>
            </div>

            <!-- Scrollable Interactive Content Body -->
            <div class="p-5 sm:p-7 overflow-y-auto space-y-6">
              <!-- BLOCK 1: INTERACTIVE BEFORE / AFTER SCENE -->
              <div
                v-if="hasScene"
                class="rounded-3xl overflow-hidden bg-[#0e2224] border border-[#1b4d4f]/15 shadow-lg"
              >
                <div
                  role="button"
                  tabindex="0"
                  :aria-pressed="isSceneRevealed"
                  @click="toggleScene"
                  @keydown.enter.prevent="toggleScene"
                  @keydown.space.prevent="toggleScene"
                  class="relative aspect-[16/10] w-full overflow-hidden cursor-pointer select-none bg-[#0a1b1c]"
                >
                  <!-- Before Image -->
                  <img
                    v-if="sceneBeforeUrl"
                    :src="sceneBeforeUrl"
                    :alt="highlight.title"
                    class="w-full h-full object-cover object-center transition-all duration-1000 ease-out"
                    :class="[
                      isSceneRevealed && sceneAfterUrl ? 'scale-[1.03]' : 'scale-100',
                      isSceneRevealed && !sceneAfterUrl && highlight.scene?.effect === 'dark_sky'
                        ? 'brightness-[0.45] contrast-125 saturate-75'
                        : ''
                    ]"
                  />

                  <!-- After Image (Pixel-aligned crossfade) -->
                  <img
                    v-if="sceneAfterUrl"
                    :src="sceneAfterUrl"
                    alt=""
                    aria-hidden="true"
                    class="pointer-events-none absolute inset-0 w-full h-full object-cover object-center transition-all duration-1000 ease-out"
                    :class="isSceneRevealed ? 'opacity-100 scale-[1.03]' : 'opacity-0 scale-100'"
                  />

                  <!-- Dynamic Atmospheric Effect Layer -->
                  <div
                    aria-hidden="true"
                    class="pointer-events-none absolute inset-0 transition-opacity duration-1000"
                    :class="[
                      `scene-fx--${highlight.scene?.effect || 'golden_dawn'}`,
                      isSceneRevealed ? 'opacity-100' : 'opacity-0'
                    ]"
                  ></div>

                  <!-- Twinkling Starlight Particles for starlight / golden_dawn -->
                  <div
                    v-if="
                      highlight.scene?.effect === 'starlight' ||
                      highlight.scene?.effect === 'fire_pentecost'
                    "
                    aria-hidden="true"
                    class="pointer-events-none absolute inset-0 transition-opacity duration-700"
                    :class="isSceneRevealed ? 'opacity-100' : 'opacity-0'"
                  >
                    <span class="seasonal-spark" style="left: 22%; top: 24%; animation-delay: 0s;"></span>
                    <span class="seasonal-spark" style="left: 48%; top: 14%; animation-delay: 0.5s;"></span>
                    <span class="seasonal-spark" style="left: 74%; top: 26%; animation-delay: 1s;"></span>
                    <span class="seasonal-spark" style="left: 36%; top: 38%; animation-delay: 1.4s;"></span>
                    <span class="seasonal-spark" style="left: 62%; top: 34%; animation-delay: 0.8s;"></span>
                  </div>

                  <!-- Bottom vignette -->
                  <div
                    aria-hidden="true"
                    class="pointer-events-none absolute inset-x-0 bottom-0 h-24 bg-gradient-to-t from-black/80 via-black/30 to-transparent"
                  ></div>

                  <!-- Revealed Message Overlay -->
                  <transition name="fade">
                    <div
                      v-if="isSceneRevealed && highlight.scene?.revealed_message"
                      class="absolute inset-x-4 bottom-4 z-10 text-center pointer-events-none"
                    >
                      <p
                        class="inline-block px-4 py-2 rounded-2xl bg-black/65 backdrop-blur-md border border-[#f3d078]/45 text-[#f7dc92] text-xs sm:text-sm font-semibold shadow-lg"
                      >
                        {{ highlight.scene.revealed_message }}
                      </p>
                    </div>
                  </transition>
                </div>

                <!-- Scene Action Control Bar -->
                <div class="px-5 py-3.5 bg-[#122e30] flex flex-wrap items-center justify-between gap-3">
                  <span class="text-xs text-white/75">
                    {{
                      isSceneRevealed
                        ? 'Toca de nuevo si deseas volver al inicio'
                        : 'Toca la escena o el botón para vivir este momento'
                    }}
                  </span>
                  <button
                    type="button"
                    @click="toggleScene"
                    class="inline-flex items-center gap-2 px-5 py-2 rounded-[9999px] font-headline text-[11px] font-extrabold uppercase tracking-widest smooth-transition active:scale-95 cursor-pointer"
                    :class="
                      isSceneRevealed
                        ? 'bg-white/15 text-white border border-white/25 hover:bg-white/25'
                        : themeConfig.buttonBg
                    "
                  >
                    <span class="material-symbols-outlined text-sm">
                      {{ isSceneRevealed ? 'replay' : 'touch_app' }}
                    </span>
                    <span>
                      {{
                        isSceneRevealed
                          ? 'Ver inicio'
                          : highlight.scene?.action_label || 'Descubrir escena'
                      }}
                    </span>
                  </button>
                </div>
              </div>

              <!-- Reflection / Message Body -->
              <div
                v-if="highlight.reflection"
                class="bg-white rounded-2xl p-5 border border-[#1b4d4f]/10 text-[#323a3a] text-sm sm:text-base leading-relaxed space-y-3 seasonal-prose"
                v-html="highlight.reflection"
              ></div>

              <!-- BLOCK 2: DAILY STEPS / NOVENA -->
              <div
                v-if="dailySteps.length > 0"
                class="bg-white rounded-2xl p-5 sm:p-6 border border-[#1b4d4f]/12 shadow-sm space-y-4"
              >
                <div class="flex items-center justify-between gap-2">
                  <h3
                    class="font-headline text-sm sm:text-base font-extrabold uppercase tracking-wider text-[#1b4d4f] flex items-center gap-2"
                  >
                    <span class="material-symbols-outlined text-lg text-[#d49e35]">calendar_month</span>
                    Camino por Días
                  </h3>
                  <span class="text-[11px] font-headline font-bold text-[#707979] uppercase">
                    {{ dailySteps.length }} {{ dailySteps.length === 1 ? 'día' : 'días' }}
                  </span>
                </div>

                <!-- Day Selector Pills -->
                <div class="flex flex-wrap gap-2">
                  <button
                    v-for="(step, idx) in dailySteps"
                    :key="step.day_number"
                    type="button"
                    @click="activeStepIndex = idx"
                    class="px-3.5 py-1.5 rounded-[9999px] font-headline text-xs font-extrabold uppercase tracking-wider smooth-transition cursor-pointer border"
                    :class="
                      activeStepIndex === idx
                        ? 'bg-[#1b4d4f] text-white border-[#1b4d4f] shadow-sm'
                        : 'bg-[#f4f7f6] text-[#1b4d4f] border-[#1b4d4f]/15 hover:border-[#1b4d4f]/40'
                    "
                  >
                    Día {{ step.day_number }}
                  </button>
                </div>

                <!-- Selected Day Content -->
                <div v-if="activeStep" class="rounded-2xl bg-[#f6f9f8] p-4 sm:p-5 border border-[#1b4d4f]/10 space-y-3">
                  <h4 class="font-headline font-extrabold text-base sm:text-lg text-[#1b4d4f]">
                    {{ activeStep.title }}
                  </h4>
                  <p v-if="activeStep.reflection" class="text-sm text-[#404848] leading-relaxed whitespace-pre-line">
                    {{ activeStep.reflection }}
                  </p>
                  <div
                    v-if="activeStep.prayer"
                    class="p-3.5 rounded-xl bg-white border-l-4 border-[#d49e35] text-sm italic text-[#1b4d4f] leading-relaxed whitespace-pre-line"
                  >
                    <span class="block not-italic font-headline text-[10px] font-extrabold uppercase tracking-widest text-[#d49e35] mb-1">
                      Oración del día
                    </span>
                    {{ activeStep.prayer }}
                  </div>
                </div>
              </div>

              <!-- BLOCK 3: INTERACTIVE BIBLE TRIVIA -->
              <div
                v-if="triviaQuestions.length > 0"
                class="bg-white rounded-2xl p-5 sm:p-6 border border-[#1b4d4f]/12 shadow-sm space-y-4"
              >
                <div class="flex items-center justify-between gap-2">
                  <h3
                    class="font-headline text-sm sm:text-base font-extrabold uppercase tracking-wider text-[#1b4d4f] flex items-center gap-2"
                  >
                    <span class="material-symbols-outlined text-lg text-[#d49e35]">quiz</span>
                    Trivia Bíblica
                  </h3>
                  <span
                    v-if="!triviaCompleted"
                    class="text-[11px] font-headline font-bold text-[#007681] uppercase"
                  >
                    Pregunta {{ triviaIndex + 1 }} de {{ triviaQuestions.length }}
                  </span>
                </div>

                <!-- Active Question -->
                <div v-if="!triviaCompleted && currentTriviaQuestion" class="space-y-3.5">
                  <p class="font-headline font-bold text-base text-[#1b4d4f] leading-snug">
                    {{ currentTriviaQuestion.question }}
                  </p>

                  <div class="space-y-2.5">
                    <button
                      v-for="(option, optIdx) in currentTriviaQuestion.options"
                      :key="optIdx"
                      type="button"
                      @click="selectTriviaOption(optIdx)"
                      :disabled="selectedOption !== null"
                      class="w-full text-left px-4 py-3 rounded-xl border text-sm font-medium smooth-transition flex items-center justify-between gap-3"
                      :class="[
                        selectedOption === null
                          ? 'bg-[#f6f9f8] border-[#1b4d4f]/15 text-[#1c2424] hover:border-[#1b4d4f] hover:bg-white cursor-pointer'
                          : optIdx === currentTriviaQuestion.correct_index
                            ? 'bg-emerald-50 border-emerald-500 text-emerald-900 font-bold'
                            : selectedOption === optIdx
                              ? 'bg-rose-50 border-rose-400 text-rose-900'
                              : 'bg-[#f6f9f8]/60 border-[#1b4d4f]/10 text-[#707979]'
                      ]"
                    >
                      <span>{{ option }}</span>
                      <span
                        v-if="selectedOption !== null && optIdx === currentTriviaQuestion.correct_index"
                        class="material-symbols-outlined text-lg text-emerald-600 shrink-0"
                      >
                        check_circle
                      </span>
                      <span
                        v-else-if="selectedOption === optIdx && optIdx !== currentTriviaQuestion.correct_index"
                        class="material-symbols-outlined text-lg text-rose-500 shrink-0"
                      >
                        cancel
                      </span>
                    </button>
                  </div>

                  <!-- Explanation + Next Button -->
                  <transition name="fade">
                    <div
                      v-if="selectedOption !== null"
                      class="p-4 rounded-xl bg-[#eaf2f1] border border-[#1b4d4f]/15 space-y-3"
                    >
                      <p
                        v-if="currentTriviaQuestion.explanation"
                        class="text-xs sm:text-sm text-[#1b4d4f] leading-relaxed"
                      >
                        {{ currentTriviaQuestion.explanation }}
                      </p>
                      <button
                        type="button"
                        @click="nextTriviaQuestion"
                        class="inline-flex items-center gap-1.5 px-5 py-2 rounded-[9999px] bg-[#1b4d4f] hover:bg-[#007681] text-white font-headline text-xs font-extrabold uppercase tracking-widest smooth-transition cursor-pointer"
                      >
                        <span>
                          {{
                            triviaIndex + 1 < triviaQuestions.length
                              ? 'Siguiente pregunta'
                              : 'Ver resultado'
                          }}
                        </span>
                        <span class="material-symbols-outlined text-sm">arrow_forward</span>
                      </button>
                    </div>
                  </transition>
                </div>

                <!-- Trivia Completed Summary -->
                <div v-else class="text-center py-4 space-y-3 bg-[#f6f9f8] rounded-2xl p-5">
                  <div
                    class="w-12 h-12 rounded-[9999px] bg-[#d49e35]/20 text-[#d49e35] flex items-center justify-center mx-auto"
                  >
                    <span class="material-symbols-outlined text-2xl">emoji_events</span>
                  </div>
                  <h4 class="font-headline font-extrabold text-lg text-[#1b4d4f]">
                    ¡Respondiste {{ triviaScore }} de {{ triviaQuestions.length }}!
                  </h4>
                  <p class="text-xs sm:text-sm text-[#404848]">
                    «Lámpara es tu palabra para mis pasos, luz en mi sendero.» — Salmo 119, 105
                  </p>
                  <button
                    type="button"
                    @click="restartTrivia"
                    class="inline-flex items-center gap-1.5 px-5 py-2 rounded-[9999px] bg-white border border-[#1b4d4f]/25 hover:border-[#1b4d4f] text-[#1b4d4f] font-headline text-xs font-extrabold uppercase tracking-widest smooth-transition cursor-pointer"
                  >
                    <span class="material-symbols-outlined text-sm">replay</span>
                    Volver a intentar
                  </button>
                </div>
              </div>

              <!-- BLOCK 4: COMMUNITY CHALLENGE -->
              <div
                v-if="hasChallenge"
                class="rounded-2xl p-5 sm:p-6 bg-gradient-to-br from-[#1b4d4f] to-[#113436] text-white space-y-4 shadow-md"
              >
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <span
                    class="inline-flex items-center gap-1.5 text-[11px] font-headline font-extrabold uppercase tracking-widest text-[#f3d078]"
                  >
                    <span class="material-symbols-outlined text-base">volunteer_activism</span>
                    Propósito Comunitario
                  </span>
                  <span
                    class="inline-flex items-center gap-1.5 px-3 py-1 rounded-[9999px] bg-white/12 text-[11px] font-headline font-bold text-white/95"
                  >
                    <span class="material-symbols-outlined text-xs text-[#f3d078]">groups</span>
                    {{ challengeCount }}
                    {{ challengeCount === 1 ? 'hermano unido' : 'hermanos unidos' }}
                  </span>
                </div>

                <p class="text-sm sm:text-base text-white/95 leading-relaxed font-medium">
                  {{ highlight.challenge?.text }}
                </p>

                <div class="flex flex-wrap items-center gap-3">
                  <button
                    type="button"
                    @click="joinChallenge"
                    :disabled="hasJoinedChallenge || isJoiningChallenge"
                    class="inline-flex items-center gap-2 px-6 py-2.5 rounded-[9999px] font-headline text-xs font-black uppercase tracking-widest smooth-transition cursor-pointer disabled:cursor-default"
                    :class="
                      hasJoinedChallenge
                        ? 'bg-emerald-500/25 border border-emerald-400/50 text-emerald-200'
                        : 'bg-[#d49e35] hover:bg-[#e5b148] text-[#102e30] shadow-lg active:scale-95'
                    "
                  >
                    <span class="material-symbols-outlined text-base">
                      {{ hasJoinedChallenge ? 'check_circle' : 'favorite' }}
                    </span>
                    <span v-if="isJoiningChallenge">Registrando...</span>
                    <span v-else-if="hasJoinedChallenge">¡Aceptaste el reto hoy!</span>
                    <span v-else>{{ highlight.challenge?.button_label || 'Acepto este reto' }}</span>
                  </button>

                  <span v-if="challengeFeedback" class="text-xs text-[#f3d078]">
                    {{ challengeFeedback }}
                  </span>
                </div>
              </div>

              <!-- Optional External CTA -->
              <div v-if="hasCta" class="flex justify-center pt-1">
                <a
                  :href="highlight.cta?.url || '#'"
                  :target="highlight.cta?.url?.startsWith('http') ? '_blank' : undefined"
                  :rel="highlight.cta?.url?.startsWith('http') ? 'noopener noreferrer' : undefined"
                  @click="handleCtaClick"
                  class="inline-flex items-center gap-2 px-7 py-3 rounded-[9999px] bg-[#1b4d4f] hover:bg-[#007681] text-white font-headline text-xs font-extrabold uppercase tracking-widest shadow-md smooth-transition active:scale-95"
                >
                  <span>{{ highlight.cta?.label }}</span>
                  <span class="material-symbols-outlined text-base">open_in_new</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </transition>
    </Teleport>
  </div>
</template>

<style scoped>
.ribbon-shimmer {
  background: linear-gradient(
    110deg,
    transparent 20%,
    rgba(255, 255, 255, 0.08) 50%,
    transparent 80%
  );
  background-size: 220% 100%;
  animation: ribbonSweep 7s ease-in-out infinite;
}

/* Scene Atmospheric Effects */
.scene-fx--golden_dawn {
  background: radial-gradient(
    circle at 50% 38%,
    rgba(255, 236, 173, 0.45) 0%,
    rgba(212, 158, 53, 0.22) 45%,
    transparent 78%
  );
  mix-blend-mode: screen;
}

.scene-fx--dark_sky {
  background: linear-gradient(
    to bottom,
    rgba(6, 10, 18, 0.72) 0%,
    rgba(12, 16, 28, 0.35) 55%,
    rgba(8, 12, 20, 0.55) 100%
  );
}

.scene-fx--light_rays {
  background: conic-gradient(
    from 162deg at 50% -4%,
    transparent 0deg,
    rgba(255, 244, 202, 0.52) 12deg,
    rgba(255, 255, 240, 0.68) 20deg,
    rgba(243, 208, 120, 0.35) 28deg,
    transparent 40deg
  );
  mix-blend-mode: screen;
}

.scene-fx--fire_pentecost {
  background: radial-gradient(
    ellipse at 50% 92%,
    rgba(255, 136, 36, 0.48) 0%,
    rgba(220, 62, 24, 0.24) 42%,
    transparent 75%
  );
  mix-blend-mode: screen;
}

.scene-fx--starlight {
  background: radial-gradient(
    circle at 50% 18%,
    rgba(255, 248, 214, 0.55) 0%,
    rgba(243, 208, 120, 0.22) 32%,
    transparent 68%
  );
  mix-blend-mode: screen;
}

.seasonal-spark {
  position: absolute;
  width: 6px;
  height: 6px;
  border-radius: 9999px;
  background: radial-gradient(circle, #ffffff 0%, #f3d078 55%, transparent 100%);
  box-shadow: 0 0 12px 2px rgba(255, 240, 185, 0.9);
  animation: sparkTwinkle 2.4s ease-in-out infinite;
}

.seasonal-prose :deep(p) {
  margin-bottom: 0.65rem;
}

.seasonal-prose :deep(p:last-child) {
  margin-bottom: 0;
}

.modal-fade-enter-active,
.modal-fade-leave-active,
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.28s cubic-bezier(0.16, 1, 0.3, 1);
}

.modal-fade-enter-from,
.modal-fade-leave-to,
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@keyframes ribbonSweep {
  0% {
    background-position: 160% 0;
  }
  100% {
    background-position: -60% 0;
  }
}

@keyframes sparkTwinkle {
  0%,
  100% {
    opacity: 0.25;
    transform: scale(0.75);
  }
  50% {
    opacity: 1;
    transform: scale(1.25);
  }
}

@media (prefers-reduced-motion: reduce) {
  .ribbon-shimmer,
  .seasonal-spark {
    animation: none;
  }
}
</style>
