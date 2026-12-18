<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const isVisible = ref(true)
const isExiting = ref(false)

let safetyTimer: ReturnType<typeof setTimeout> | null = null
let hideTimer: ReturnType<typeof setTimeout> | null = null
let dismissed = false

const MIN_DISPLAY_MS = 550
const MAX_WAIT_MS = 2200
const mountedAt = Date.now()

const dismissSplash = () => {
  if (dismissed) return
  dismissed = true

  const elapsed = Date.now() - mountedAt
  const remaining = Math.max(0, MIN_DISPLAY_MS - elapsed)

  hideTimer = setTimeout(() => {
    isExiting.value = true
    document.body.style.overflow = ''
    setTimeout(() => {
      isVisible.value = false
    }, 520)
  }, remaining)
}

onMounted(() => {
  document.body.style.overflow = 'hidden'

  // Hard safety ceiling so the splash never blocks slow connections
  safetyTimer = setTimeout(() => {
    dismissSplash()
  }, MAX_WAIT_MS)

  const fontsReady =
    typeof document !== 'undefined' && 'fonts' in document
      ? document.fonts.ready.catch(() => undefined)
      : Promise.resolve()

  const windowLoaded =
    document.readyState === 'complete'
      ? Promise.resolve()
      : new Promise<void>((resolve) => {
          window.addEventListener('load', () => resolve(), { once: true })
        })

  // On the Home view, also wait briefly for the first Hero banner image
  const hash = window.location.hash.replace('#', '').split('/')[0] || ''
  const isHomeRoute = !hash || hash === 'home'

  const heroReady = isHomeRoute
    ? new Promise<void>((resolve) => {
        if ((window as any).__rccHeroBannerReady) {
          resolve()
          return
        }
        window.addEventListener('hero-banner-ready', () => resolve(), { once: true })
      })
    : Promise.resolve()

  Promise.all([fontsReady, windowLoaded, heroReady]).then(() => {
    dismissSplash()
  })
})

onUnmounted(() => {
  if (safetyTimer) clearTimeout(safetyTimer)
  if (hideTimer) clearTimeout(hideTimer)
  document.body.style.overflow = ''
})
</script>

<template>
  <div
    v-if="isVisible"
    aria-live="polite"
    aria-label="Cargando Resucitados RCC"
    :class="[
      'fixed inset-0 z-[120] flex flex-col items-center justify-center bg-gradient-to-b from-[#0e2d2f] via-[#1b4d4f] to-[#0f3133] text-white font-jakarta select-none transition-all duration-500 ease-out',
      isExiting ? 'opacity-0 scale-[1.02] pointer-events-none' : 'opacity-100 scale-100'
    ]"
  >
    <!-- Soft golden radial aura behind emblem -->
    <div
      aria-hidden="true"
      class="pointer-events-none absolute w-72 h-72 rounded-[9999px] bg-[#d49e35]/18 blur-3xl splash-pulse"
    ></div>

    <div class="relative z-10 flex flex-col items-center text-center px-6">
      <!-- Animated Golden Ring + Community Logo -->
      <div class="relative w-24 h-24 sm:w-28 sm:h-28 flex items-center justify-center mb-6">
        <div
          aria-hidden="true"
          class="absolute inset-0 rounded-[9999px] border-2 border-[#f3d078]/25"
        ></div>
        <div
          aria-hidden="true"
          class="absolute inset-0 rounded-[9999px] border-2 border-transparent border-t-[#f3d078] border-r-[#d49e35]/60 splash-spin"
        ></div>
        <div
          class="w-18 h-18 sm:w-20 sm:h-20 rounded-[9999px] bg-[#0f2f31]/90 border border-white/15 flex items-center justify-center p-3 shadow-2xl"
        >
          <img
            src="/img/icon.png"
            alt="Resucitados RCC"
            class="w-full h-full object-contain"
          />
        </div>
      </div>

      <!-- Brand Title -->
      <h1
        class="font-headline font-black text-2xl sm:text-3xl tracking-[0.22em] uppercase text-white"
      >
        Resucitados
      </h1>
      <p class="mt-1.5 text-[11px] sm:text-xs font-headline font-bold uppercase tracking-[0.24em] text-[#f3d078]/90">
        Renovación Católica Carismática
      </p>

      <!-- Subtle Golden Progress Shimmer Bar -->
      <div class="mt-6 w-40 h-1 rounded-[9999px] bg-white/12 overflow-hidden">
        <div class="h-full w-1/2 rounded-[9999px] bg-gradient-to-r from-transparent via-[#f3d078] to-transparent splash-bar"></div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.splash-spin {
  animation: splashRotate 1.6s cubic-bezier(0.55, 0.25, 0.45, 0.75) infinite;
}

.splash-pulse {
  animation: splashAura 2.6s ease-in-out infinite;
}

.splash-bar {
  animation: splashSweep 1.3s ease-in-out infinite;
}

@keyframes splashRotate {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

@keyframes splashAura {
  0%,
  100% {
    opacity: 0.55;
    transform: scale(0.95);
  }
  50% {
    opacity: 1;
    transform: scale(1.08);
  }
}

@keyframes splashSweep {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(260%);
  }
}

@media (prefers-reduced-motion: reduce) {
  .splash-spin,
  .splash-pulse,
  .splash-bar {
    animation: none;
  }
}
</style>
