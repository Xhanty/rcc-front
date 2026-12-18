<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import { resolveEventImageUrl } from '../utils/image'

interface GlobalAnnouncement {
  id: number
  title: string
  badge_label: string | null
  description: string | null
  image_url: string | null
  cta_label: string | null
  cta_url: string | null
  open_in_new_tab: boolean
  display_style: 'floating_card' | 'modal_popup' | 'top_bar' | string
  accent_color: 'amber' | 'teal' | 'emerald' | 'rose' | string
  starts_at: string | null
  ends_at: string | null
  sort_order: number
}

interface AccentTheme {
  ringGradient: string
  badgeBg: string
  topBarBg: string
  ctaBg: string
  dotBg: string
  softBorder: string
}

const amberTheme: AccentTheme = {
  ringGradient: 'from-[#f6d365] via-[#d49e35] to-[#e07a22]',
  badgeBg: 'bg-[#d49e35] text-[#142021]',
  topBarBg: 'from-[#2d2107] via-[#4a3509] to-[#2d2107] border-[#f3d078]/40',
  ctaBg: 'bg-[#d49e35] hover:bg-[#b88628] text-white',
  dotBg: 'bg-[#f3d078]',
  softBorder: 'border-[#d49e35]/40'
}

const accentThemes: Record<string, AccentTheme> = {
  amber: amberTheme,
  teal: {
    ringGradient: 'from-[#5eead4] via-[#007681] to-[#1b4d4f]',
    badgeBg: 'bg-[#007681] text-white',
    topBarBg: 'from-[#0e2d2f] via-[#1b4d4f] to-[#0e2d2f] border-[#5eead4]/35',
    ctaBg: 'bg-[#1b4d4f] hover:bg-[#007681] text-white',
    dotBg: 'bg-[#5eead4]',
    softBorder: 'border-[#007681]/40'
  },
  emerald: {
    ringGradient: 'from-[#6ee7b7] via-[#10b981] to-[#047857]',
    badgeBg: 'bg-[#059669] text-white',
    topBarBg: 'from-[#063326] via-[#0b4f3b] to-[#063326] border-[#6ee7b7]/35',
    ctaBg: 'bg-[#059669] hover:bg-[#047857] text-white',
    dotBg: 'bg-[#6ee7b7]',
    softBorder: 'border-[#10b981]/40'
  },
  rose: {
    ringGradient: 'from-[#fda4af] via-[#e11d48] to-[#9f1239]',
    badgeBg: 'bg-[#e11d48] text-white',
    topBarBg: 'from-[#3b0a18] via-[#661229] to-[#3b0a18] border-[#fda4af]/35',
    ctaBg: 'bg-[#e11d48] hover:bg-[#be123c] text-white',
    dotBg: 'bg-[#fda4af]',
    softBorder: 'border-[#e11d48]/40'
  }
}

const announcements = ref<GlobalAnnouncement[]>([])
const activeIndex = ref(0)
const isModalOpen = ref(false)
const isMinimized = ref(false)
const isTopBarDismissed = ref(false)
const isReadyToShow = ref(false)
const brokenImages = ref<Record<number, boolean>>({})

let popupTimer: ReturnType<typeof setTimeout> | null = null

const primaryAnnouncement = computed<GlobalAnnouncement | null>(
  () => announcements.value[0] ?? null
)

const activeAnnouncement = computed<GlobalAnnouncement | null>(
  () => announcements.value[activeIndex.value] ?? announcements.value[0] ?? null
)

const getTheme = (item: GlobalAnnouncement | null): AccentTheme => {
  const key = (item?.accent_color || 'amber').toLowerCase()
  return accentThemes[key] ?? amberTheme
}

const getImage = (item: GlobalAnnouncement | null): string => {
  if (!item || !item.image_url || brokenImages.value[item.id]) return ''
  return resolveEventImageUrl(item.image_url)
}

const markImageBroken = (id: number) => {
  brokenImages.value = { ...brokenImages.value, [id]: true }
}

const getMinimizeKey = (id: number) => `rcc_ann_min_${id}`
const getTopBarKey = (id: number) => `rcc_ann_bar_${id}`
const getPopupDayKey = (id: number) => {
  const today = new Date().toISOString().slice(0, 10)
  return `rcc_ann_popup_${id}_${today}`
}

const mapAnnouncement = (raw: any): GlobalAnnouncement => ({
  id: Number(raw.id),
  title: raw.title || '',
  badge_label: raw.badge_label || null,
  description: raw.description || null,
  image_url: raw.image_url || null,
  cta_label: raw.cta_label || null,
  cta_url: raw.cta_url || null,
  open_in_new_tab: raw.open_in_new_tab !== undefined ? Boolean(raw.open_in_new_tab) : true,
  display_style: raw.display_style || 'floating_card',
  accent_color: raw.accent_color || 'amber',
  starts_at: raw.starts_at || null,
  ends_at: raw.ends_at || null,
  sort_order: typeof raw.sort_order === 'number' ? raw.sort_order : 0
})

const fetchAnnouncements = async () => {
  try {
    const baseUrl = import.meta.env.VITE_API_URL
    const apiKey = import.meta.env.VITE_API_KEY
    if (!baseUrl || !apiKey) return

    const response = await fetch(`${baseUrl}configuration/announcements`, {
      method: 'GET',
      headers: {
        Accept: 'application/json',
        'X-API-KEY': apiKey
      }
    })

    if (!response.ok) return
    const resJson = await response.json()
    const rawList = Array.isArray(resJson) ? resJson : resJson?.data || []
    if (!Array.isArray(rawList) || rawList.length === 0) {
      announcements.value = []
      return
    }

    const mapped = rawList
      .map(mapAnnouncement)
      .filter((a) => Boolean(a.title))
      .sort((a, b) => a.sort_order - b.sort_order)

    announcements.value = mapped
    activeIndex.value = 0

    const first = mapped[0]
    if (!first) return

    // Restore session minimized / dismissed states
    try {
      isMinimized.value = Boolean(sessionStorage.getItem(getMinimizeKey(first.id)))
      isTopBarDismissed.value = Boolean(sessionStorage.getItem(getTopBarKey(first.id)))
    } catch {
      isMinimized.value = false
      isTopBarDismissed.value = false
    }

    // Show immediately so it is already in place the instant the Splash Loader lifts
    isReadyToShow.value = true

    // Handle automatic modal_popup once per day per announcement id
    if (first.display_style === 'modal_popup') {
      isMinimized.value = true
      let alreadyShownToday = false
      try {
        alreadyShownToday = Boolean(localStorage.getItem(getPopupDayKey(first.id)))
      } catch {
        alreadyShownToday = false
      }

      if (!alreadyShownToday) {
        popupTimer = setTimeout(() => {
          isModalOpen.value = true
          try {
            localStorage.setItem(getPopupDayKey(first.id), '1')
          } catch {
            // Ignore storage errors
          }
        }, 1600)
      }
    }
  } catch (error) {
    console.error('Error fetching global announcements:', error)
  }
}

const openAnnouncementModal = (index = 0) => {
  activeIndex.value = Math.min(Math.max(0, index), Math.max(0, announcements.value.length - 1))
  isModalOpen.value = true
}

const closeAnnouncementModal = () => {
  isModalOpen.value = false
}

const minimizeFloatingCard = () => {
  isMinimized.value = true
  if (primaryAnnouncement.value) {
    try {
      sessionStorage.setItem(getMinimizeKey(primaryAnnouncement.value.id), '1')
    } catch {
      // Ignore storage errors
    }
  }
}

const dismissTopBar = () => {
  isTopBarDismissed.value = true
  if (primaryAnnouncement.value) {
    try {
      sessionStorage.setItem(getTopBarKey(primaryAnnouncement.value.id), '1')
    } catch {
      // Ignore storage errors
    }
  }
}

const prevAnnouncement = () => {
  if (announcements.value.length <= 1) return
  activeIndex.value =
    (activeIndex.value - 1 + announcements.value.length) % announcements.value.length
}

const nextAnnouncement = () => {
  if (announcements.value.length <= 1) return
  activeIndex.value = (activeIndex.value + 1) % announcements.value.length
}

const getResolvedHref = (url: string | null): string => {
  if (!url) return '#'
  const trimmed = url.trim()
  // Map root-relative paths like "/events" to hash routing "#events" used by App.vue
  if (trimmed.startsWith('/') && !trimmed.startsWith('//')) {
    return `#${trimmed.slice(1)}`
  }
  return trimmed
}

const isExternalUrl = (url: string | null): boolean => {
  if (!url) return false
  return /^https?:\/\//i.test(url.trim())
}

const handleCtaClick = (item: GlobalAnnouncement) => {
  if (!isExternalUrl(item.cta_url)) {
    closeAnnouncementModal()
  }
}

watch(isModalOpen, (open) => {
  document.body.style.overflow = open ? 'hidden' : ''
})

onMounted(() => {
  fetchAnnouncements()
})

onUnmounted(() => {
  if (popupTimer) clearTimeout(popupTimer)
  document.body.style.overflow = ''
})
</script>

<template>
  <div v-if="primaryAnnouncement" class="font-jakarta">
    <!-- ============================================================ -->
    <!-- STYLE 1: TOP BAR (display_style === 'top_bar')               -->
    <!-- ============================================================ -->
    <transition name="slide-down">
      <div
        v-if="primaryAnnouncement.display_style === 'top_bar' && !isTopBarDismissed && isReadyToShow"
        class="sticky top-0 z-[68] bg-gradient-to-r text-white border-b px-4 py-2.5 shadow-lg"
        :class="getTheme(primaryAnnouncement).topBarBg"
      >
        <div class="max-w-7xl mx-auto flex items-center justify-between gap-3">
          <button
            type="button"
            @click="openAnnouncementModal(0)"
            class="flex flex-wrap items-center gap-2 sm:gap-3 text-left min-w-0 cursor-pointer group"
          >
            <span
              v-if="primaryAnnouncement.badge_label"
              class="px-2.5 py-0.5 rounded-[9999px] font-headline text-[10px] font-black uppercase tracking-widest shrink-0"
              :class="getTheme(primaryAnnouncement).badgeBg"
            >
              {{ primaryAnnouncement.badge_label }}
            </span>
            <span class="text-xs sm:text-sm font-semibold text-white/95 group-hover:text-white truncate">
              {{ primaryAnnouncement.title }}
            </span>
          </button>

          <div class="flex items-center gap-2 shrink-0">
            <button
              type="button"
              @click="openAnnouncementModal(0)"
              class="px-3.5 py-1.5 rounded-[9999px] font-headline text-[10px] sm:text-[11px] font-extrabold uppercase tracking-wider smooth-transition cursor-pointer"
              :class="getTheme(primaryAnnouncement).ctaBg"
            >
              {{ primaryAnnouncement.cta_label || 'Ver más' }}
            </button>
            <button
              type="button"
              @click="dismissTopBar"
              aria-label="Cerrar anuncio"
              class="w-7 h-7 rounded-[9999px] bg-white/10 hover:bg-white/20 text-white flex items-center justify-center smooth-transition cursor-pointer"
            >
              <span class="material-symbols-outlined text-base">close</span>
            </button>
          </div>
        </div>
      </div>
    </transition>

    <!-- ============================================================ -->
    <!-- STYLE 2 & 3: FLOATING STORY PILL + MINIMIZABLE STORY BUBBLE  -->
    <!-- Bottom-left so it NEVER collides with PrayerFab (bottom-right)-->
    <!-- ============================================================ -->
    <div
      v-if="
        primaryAnnouncement.display_style !== 'top_bar' &&
        isReadyToShow &&
        !isModalOpen
      "
      class="fixed bottom-6 left-3.5 sm:left-6 z-[70] max-w-[calc(100vw-6.5rem)]"
    >
      <transition name="pill-pop" mode="out-in">
        <!-- EXPANDED FLOATING STORY PILL (compact & sleek on mobile, richer on desktop) -->
        <div
          v-if="!isMinimized"
          key="expanded"
          class="flex items-center gap-2 sm:gap-3 bg-[#102e30]/95 backdrop-blur-md text-white pl-1.5 pr-2 py-1.5 sm:pl-2 sm:pr-2.5 sm:py-2 rounded-[9999px] shadow-2xl border max-w-[235px] sm:max-w-[335px]"
          :class="getTheme(primaryAnnouncement).softBorder"
        >
          <!-- Clickable Story Thumbnail + Title -->
          <button
            type="button"
            @click="openAnnouncementModal(0)"
            class="flex items-center gap-2 sm:gap-3 min-w-0 text-left cursor-pointer group"
          >
            <!-- Instagram-Stories Animated Ring around Thumbnail -->
            <div class="relative shrink-0">
              <div
                class="w-9 h-9 sm:w-12 sm:h-12 rounded-[9999px] p-[2px] sm:p-[2.5px] bg-gradient-to-tr story-ring-spin"
                :class="getTheme(primaryAnnouncement).ringGradient"
              >
                <div class="w-full h-full rounded-[9999px] bg-[#102e30] p-[1.5px] sm:p-[2px] overflow-hidden">
                  <img
                    v-if="getImage(primaryAnnouncement)"
                    :src="getImage(primaryAnnouncement)"
                    :alt="primaryAnnouncement.title"
                    @error="markImageBroken(primaryAnnouncement.id)"
                    class="w-full h-full object-cover rounded-[9999px]"
                  />
                  <img
                    v-else
                    src="/img/icon.png"
                    alt="Resucitados"
                    class="w-full h-full object-contain p-1 sm:p-1.5 rounded-[9999px]"
                  />
                </div>
              </div>
              <!-- Subtle live pulse dot -->
              <span
                class="absolute -top-0.5 -right-0.5 w-2.5 h-2.5 sm:w-3 sm:h-3 rounded-[9999px] ring-2 ring-[#102e30]"
                :class="getTheme(primaryAnnouncement).dotBg"
              ></span>
            </div>

            <!-- Copy (2 clean lines on mobile, 3 on desktop) -->
            <div class="min-w-0 pr-0.5 sm:pr-1">
              <span
                v-if="primaryAnnouncement.badge_label"
                class="block font-headline text-[8.5px] sm:text-[9px] font-black uppercase tracking-[0.14em] text-[#f3d078] truncate leading-tight"
              >
                {{ primaryAnnouncement.badge_label }}
              </span>
              <span class="block text-[11px] sm:text-[13px] font-bold text-white group-hover:text-[#f3d078] smooth-transition truncate leading-snug">
                {{ primaryAnnouncement.title }}
              </span>
              <span class="hidden sm:block text-[10px] text-white/70 leading-none mt-0.5">
                Toca para ver{{ announcements.length > 1 ? ` (${announcements.length} anuncios)` : '' }}
              </span>
            </div>
          </button>

          <!-- Minimize button (collapses to discreet circular Story bubble) -->
          <button
            type="button"
            @click.stop="minimizeFloatingCard"
            aria-label="Minimizar anuncio"
            title="Minimizar"
            class="w-6 h-6 sm:w-7 sm:h-7 rounded-[9999px] bg-white/10 hover:bg-white/20 text-white/80 hover:text-white flex items-center justify-center shrink-0 smooth-transition cursor-pointer"
          >
            <span class="material-symbols-outlined text-xs sm:text-sm">close</span>
          </button>
        </div>

        <!-- MINIMIZED DISCREET STORY BUBBLE -->
        <button
          v-else
          key="minimized"
          type="button"
          @click="openAnnouncementModal(0)"
          :title="primaryAnnouncement.title"
          aria-label="Ver anuncios de la comunidad"
          class="relative group cursor-pointer active:scale-95 smooth-transition"
        >
          <div
            class="w-14 h-14 rounded-[9999px] p-[3px] bg-gradient-to-tr shadow-2xl story-ring-spin group-hover:scale-105 smooth-transition"
            :class="getTheme(primaryAnnouncement).ringGradient"
          >
            <div class="w-full h-full rounded-[9999px] bg-[#102e30] p-[2px] overflow-hidden">
              <img
                v-if="getImage(primaryAnnouncement)"
                :src="getImage(primaryAnnouncement)"
                :alt="primaryAnnouncement.title"
                @error="markImageBroken(primaryAnnouncement.id)"
                class="w-full h-full object-cover rounded-[9999px]"
              />
              <img
                v-else
                src="/img/icon.png"
                alt="Anuncios Resucitados"
                class="w-full h-full object-contain p-2 rounded-[9999px]"
              />
            </div>
          </div>

          <!-- Count Badge -->
          <span
            class="absolute -top-1 -right-1 min-w-[20px] h-5 px-1 rounded-[9999px] font-headline text-[10px] font-black flex items-center justify-center ring-2 ring-[#102e30] shadow-md"
            :class="getTheme(primaryAnnouncement).badgeBg"
          >
            {{ announcements.length }}
          </span>

          <!-- Hover tooltip on desktop -->
          <span
            class="hidden sm:block absolute left-full ml-3 top-1/2 -translate-y-1/2 bg-[#102e30] text-white border border-white/15 px-3.5 py-2 rounded-[9999px] font-headline text-[11px] font-extrabold uppercase tracking-wider whitespace-nowrap opacity-0 -translate-x-2 group-hover:opacity-100 group-hover:translate-x-0 smooth-transition shadow-xl pointer-events-none"
          >
            {{ primaryAnnouncement.badge_label || 'Ver Anuncio' }}
          </span>
        </button>
      </transition>
    </div>

    <!-- ============================================================ -->
    <!-- EXPANDED ANNOUNCEMENT MODAL (Stories-style multi-announcement)-->
    <!-- ============================================================ -->
    <Teleport to="body">
      <transition name="modal-fade">
        <div
          v-if="isModalOpen && activeAnnouncement"
          @click.self="closeAnnouncementModal"
          role="dialog"
          aria-modal="true"
          :aria-label="activeAnnouncement.title"
          class="fixed inset-0 z-[90] bg-[#061416]/82 backdrop-blur-sm flex items-center justify-center p-3 sm:p-5 font-jakarta"
        >
          <div
            class="bg-white rounded-3xl shadow-2xl max-w-lg w-full max-h-[92dvh] overflow-hidden border border-[#1b4d4f]/15 flex flex-col relative"
          >
            <!-- Top Stories Progress Bars (when multiple announcements exist) -->
            <div
              v-if="announcements.length > 1"
              class="px-5 pt-3.5 pb-1 bg-[#102e30] flex items-center gap-1.5 shrink-0"
            >
              <button
                v-for="(ann, idx) in announcements"
                :key="ann.id"
                type="button"
                @click="activeIndex = idx"
                :aria-label="`Ver anuncio ${idx + 1}`"
                class="flex-1 h-1.5 rounded-[9999px] overflow-hidden bg-white/20 cursor-pointer"
              >
                <span
                  class="block h-full rounded-[9999px] transition-all duration-300"
                  :class="idx === activeIndex ? 'w-full bg-[#f3d078]' : idx < activeIndex ? 'w-full bg-white/70' : 'w-0'"
                ></span>
              </button>
            </div>

            <!-- Close Button -->
            <button
              type="button"
              @click="closeAnnouncementModal"
              aria-label="Cerrar anuncio"
              class="absolute top-3.5 right-3.5 z-30 w-9 h-9 rounded-[9999px] bg-black/45 hover:bg-black/70 text-white flex items-center justify-center smooth-transition cursor-pointer backdrop-blur-md shadow-md"
            >
              <span class="material-symbols-outlined text-xl">close</span>
            </button>

            <!-- Scrollable Body -->
            <div class="flex-1 min-h-0 overflow-y-auto overscroll-contain">
              <!-- Uncropped Flyer / Poster Showcase -->
              <div
                v-if="getImage(activeAnnouncement)"
                class="relative w-full bg-[#102e30] overflow-hidden flex items-center justify-center max-h-[52vh]"
              >
                <!-- Soft blurred backdrop so any poster aspect ratio looks seamless -->
                <img
                  :src="getImage(activeAnnouncement)"
                  alt=""
                  aria-hidden="true"
                  class="pointer-events-none absolute inset-0 w-full h-full object-cover scale-110 blur-2xl opacity-45"
                />
                <img
                  :src="getImage(activeAnnouncement)"
                  :alt="activeAnnouncement.title"
                  @error="markImageBroken(activeAnnouncement.id)"
                  class="relative z-10 w-full max-h-[52vh] object-contain"
                />
              </div>

              <!-- Content Area -->
              <div class="p-5 sm:p-7 space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <span
                    v-if="activeAnnouncement.badge_label"
                    class="inline-flex items-center gap-1.5 px-3 py-1 rounded-[9999px] font-headline text-[10px] font-black uppercase tracking-widest"
                    :class="getTheme(activeAnnouncement).badgeBg"
                  >
                    <span class="material-symbols-outlined text-xs">campaign</span>
                    {{ activeAnnouncement.badge_label }}
                  </span>

                  <span
                    v-if="announcements.length > 1"
                    class="text-[11px] font-headline font-bold text-[#707979] uppercase tracking-wider"
                  >
                    {{ activeIndex + 1 }} / {{ announcements.length }}
                  </span>
                </div>

                <h3 class="font-headline text-xl sm:text-2xl font-extrabold text-[#1b4d4f] leading-snug">
                  {{ activeAnnouncement.title }}
                </h3>

                <p
                  v-if="activeAnnouncement.description"
                  class="text-sm sm:text-[15px] text-[#404848] leading-relaxed whitespace-pre-line"
                >
                  {{ activeAnnouncement.description }}
                </p>

                <!-- CTA Button + Multi-Announcement Navigation -->
                <div class="pt-2 space-y-3">
                  <a
                    v-if="activeAnnouncement.cta_label && activeAnnouncement.cta_url"
                    :href="getResolvedHref(activeAnnouncement.cta_url)"
                    :target="
                      activeAnnouncement.open_in_new_tab && isExternalUrl(activeAnnouncement.cta_url)
                        ? '_blank'
                        : undefined
                    "
                    :rel="
                      activeAnnouncement.open_in_new_tab && isExternalUrl(activeAnnouncement.cta_url)
                        ? 'noopener noreferrer'
                        : undefined
                    "
                    @click="handleCtaClick(activeAnnouncement)"
                    class="w-full py-3.5 px-6 rounded-[9999px] font-headline text-xs font-extrabold uppercase tracking-widest shadow-lg smooth-transition active:scale-95 flex items-center justify-center gap-2"
                    :class="getTheme(activeAnnouncement).ctaBg"
                  >
                    <span>{{ activeAnnouncement.cta_label }}</span>
                    <span class="material-symbols-outlined text-base">
                      {{ isExternalUrl(activeAnnouncement.cta_url) ? 'open_in_new' : 'arrow_forward' }}
                    </span>
                  </a>

                  <!-- Previous / Next Controls when multiple announcements exist -->
                  <div
                    v-if="announcements.length > 1"
                    class="flex items-center justify-between gap-2 pt-2 border-t border-[#eaf2f1]"
                  >
                    <button
                      type="button"
                      @click="prevAnnouncement"
                      class="inline-flex items-center gap-1 px-4 py-2 rounded-[9999px] border border-[#1b4d4f]/20 text-[#1b4d4f] hover:bg-[#eaf2f1] font-headline text-[11px] font-extrabold uppercase tracking-wider smooth-transition cursor-pointer"
                    >
                      <span class="material-symbols-outlined text-sm">arrow_back</span>
                      Anterior
                    </button>
                    <button
                      type="button"
                      @click="nextAnnouncement"
                      class="inline-flex items-center gap-1 px-4 py-2 rounded-[9999px] border border-[#1b4d4f]/20 text-[#1b4d4f] hover:bg-[#eaf2f1] font-headline text-[11px] font-extrabold uppercase tracking-wider smooth-transition cursor-pointer"
                    >
                      Siguiente
                      <span class="material-symbols-outlined text-sm">arrow_forward</span>
                    </button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </transition>
    </Teleport>
  </div>
</template>

<style scoped>
.story-ring-spin {
  background-size: 160% 160%;
  animation: storyRingGlow 4s ease-in-out infinite;
}

@keyframes storyRingGlow {
  0%,
  100% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
}

.pill-pop-enter-active,
.pill-pop-leave-active {
  transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.pill-pop-enter-from,
.pill-pop-leave-to {
  opacity: 0;
  transform: translateY(14px) scale(0.92);
}

.slide-down-enter-active,
.slide-down-leave-active {
  transition: all 0.35s cubic-bezier(0.16, 1, 0.3, 1);
}

.slide-down-enter-from,
.slide-down-leave-to {
  opacity: 0;
  transform: translateY(-100%);
}

.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.28s cubic-bezier(0.16, 1, 0.3, 1);
}

.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
}

@media (prefers-reduced-motion: reduce) {
  .story-ring-spin {
    animation: none;
  }
}
</style>
