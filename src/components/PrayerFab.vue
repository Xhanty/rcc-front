<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

const isOpen = ref(false)
const requestText = ref('')
const requesterName = ref('')
const requesterEmail = ref('')
const requesterPhone = ref('')
const acceptedTerms = ref(false)
const isSubmitted = ref(false)
const isLoading = ref(false)
const petitionError = ref('')

const requiresTerms = computed(() =>
  Boolean(requesterEmail.value.trim() || requesterPhone.value.trim())
)

watch(requiresTerms, (needed) => {
  if (!needed) {
    acceptedTerms.value = false
  }
})

const openTermsModal = () => {
  window.dispatchEvent(new CustomEvent('open-terms-modal'))
}

const openModal = () => {
  isOpen.value = true
}

const toggleModal = () => {
  isOpen.value = !isOpen.value
  if (!isOpen.value) {
    isSubmitted.value = false
    requestText.value = ''
    requesterName.value = ''
    requesterEmail.value = ''
    requesterPhone.value = ''
    acceptedTerms.value = false
    petitionError.value = ''
  }
}

watch(isOpen, (open) => {
  document.body.style.overflow = open ? 'hidden' : ''
})

onMounted(() => {
  window.addEventListener('open-prayer-modal', openModal)
})

onUnmounted(() => {
  window.removeEventListener('open-prayer-modal', openModal)
  document.body.style.overflow = ''
})

const handleSubmit = async () => {
  if (!requesterName.value || !requestText.value) {
    petitionError.value = 'Tu nombre y la intención de oración son obligatorios.'
    return
  }

  if (requiresTerms.value && !acceptedTerms.value) {
    petitionError.value =
      'Debes aceptar los Términos, Condiciones y Política de Datos al incluir correo o teléfono.'
    return
  }

  isLoading.value = true
  petitionError.value = ''

  try {
    const url = `${import.meta.env.VITE_API_URL}petitions`
    const key = import.meta.env.VITE_API_KEY

    if (!url || !key) {
      throw new Error('API config is missing')
    }

    const payload = {
      name: requesterName.value,
      petition: requestText.value,
      email: requesterEmail.value || null,
      phone: requesterPhone.value ? String(requesterPhone.value) : null,
      accepted_terms: requiresTerms.value ? acceptedTerms.value : false,
      terms_version: requiresTerms.value && acceptedTerms.value ? '2026-v1' : null
    }

    const response = await fetch(url, {
      method: 'POST',
      headers: {
        'Accept': 'application/json',
        'Content-Type': 'application/json',
        'X-API-KEY': key
      },
      body: JSON.stringify(payload)
    })

    const resJson = await response.json()

    if (!response.ok) {
      if (resJson.errors) {
        const errorMsgs = Object.values(resJson.errors).flat().join(' ')
        throw new Error(errorMsgs || resJson.message || 'Error de validación.')
      }
      throw new Error(resJson.message || 'Error al enviar la petición de oración.')
    }

    isSubmitted.value = true
    isLoading.value = false
  } catch (error: any) {
    console.error('Error submitting prayer petition:', error)
    petitionError.value = error.message || 'Error al conectar con el servidor. Inténtalo de nuevo.'
    isLoading.value = false
  }
}
</script>

<template>
  <div class="fixed bottom-6 right-6 z-[70] font-jakarta">
    <!-- Floating Action Button (FAB) -->
    <button
      type="button"
      @click="toggleModal"
      class="relative w-14 h-14 bg-[#d49e35] hover:bg-[#b88628] text-white rounded-[9999px] shadow-2xl flex items-center justify-center hover:scale-105 active:scale-95 smooth-transition cursor-pointer group ring-4 ring-[#d49e35]/30"
      title="Petición de Oración"
      aria-label="Abrir formulario de petición de oración"
    >
      <span class="material-symbols-outlined text-2xl" style="font-variation-settings: 'FILL' 1;">
        volunteer_activism
      </span>
      <span
        class="hidden sm:block absolute right-full mr-3.5 bg-[#1b4d4f] text-white border border-white/15 px-4 py-2 rounded-[9999px] font-headline text-[11px] font-extrabold uppercase tracking-wider whitespace-nowrap opacity-0 translate-x-2 group-hover:opacity-100 group-hover:translate-x-0 smooth-transition shadow-xl pointer-events-none"
      >
        Pide Oración
      </span>
    </button>

    <!-- Interactive Sanctuary Prayer Modal (Teleported above Header & FAB) -->
    <Teleport to="body">
      <transition name="modal-fade">
        <div
          v-if="isOpen"
          @click.self="toggleModal"
          role="dialog"
          aria-modal="true"
          aria-label="Petición de Oración"
          class="fixed inset-0 bg-[#071a1c]/80 backdrop-blur-sm z-[90] flex items-center justify-center p-3 sm:p-5 font-jakarta"
        >
          <div
            class="bg-white rounded-3xl shadow-2xl max-w-md md:max-w-3xl w-full max-h-[92dvh] overflow-hidden border border-[#1b4d4f]/20 flex flex-col md:grid md:grid-cols-12 relative"
          >
            <!-- Close Button (always reachable on mobile & PC) -->
            <button
              type="button"
              @click="toggleModal"
              class="absolute top-3.5 right-3.5 z-30 w-9 h-9 rounded-[9999px] bg-[#1b4d4f]/90 md:bg-[#eaf2f1] hover:bg-[#1b4d4f] text-white md:text-[#1b4d4f] md:hover:text-white flex items-center justify-center smooth-transition cursor-pointer shadow-sm"
              aria-label="Cerrar"
            >
              <span class="material-symbols-outlined text-xl">close</span>
            </button>

            <!-- LEFT / TOP SANCTUARY PANEL: EL SANTÍSIMO SACRAMENTO VIVO -->
            <div
              class="shrink-0 md:col-span-5 bg-gradient-to-b from-[#092022] via-[#12393b] to-[#081d1f] text-white relative overflow-hidden flex flex-col justify-between px-5 py-4 sm:p-6 md:p-7"
            >
              <!-- Soft Golden Adoration Ambient Glow -->
              <div
                aria-hidden="true"
                class="pointer-events-none absolute top-1/3 left-1/2 -translate-x-1/2 -translate-y-1/2 w-64 h-64 rounded-[9999px] bg-[#e4b856]/20 blur-3xl monstrance-ambient"
              ></div>

              <!-- Mobile Centered Sacred Adoration Header (no avatar look) -->
              <div class="flex flex-col items-center text-center md:hidden relative z-10 pt-1 pb-1">
                <!-- Luminous Living Monstrance (Compact for Mobile) -->
                <div class="relative w-20 h-24 flex items-center justify-center mb-2">
                  <div
                    aria-hidden="true"
                    class="monstrance-aura absolute w-20 h-20 rounded-[9999px]"
                  ></div>
                  <svg
                    viewBox="0 0 160 200"
                    class="relative w-full h-full drop-shadow-[0_0_14px_rgba(243,208,120,0.55)]"
                    aria-hidden="true"
                  >
                    <defs>
                      <linearGradient id="goldMonstranceMob" x1="0%" y1="0%" x2="100%" y2="100%">
                        <stop offset="0%" stop-color="#fff4c4" />
                        <stop offset="45%" stop-color="#e8b84b" />
                        <stop offset="100%" stop-color="#a8731a" />
                      </linearGradient>
                      <radialGradient id="hostGlowMob" cx="50%" cy="50%" r="50%">
                        <stop offset="0%" stop-color="#ffffff" />
                        <stop offset="72%" stop-color="#fffdf4" />
                        <stop offset="100%" stop-color="#f7e4ad" />
                      </radialGradient>
                    </defs>

                    <!-- Top Cross -->
                    <path d="M80 8 V24 M74 14 H86" stroke="url(#goldMonstranceMob)" stroke-width="2.6" stroke-linecap="round" />

                    <!-- Sunburst Rays -->
                    <g class="monstrance-rays-spin" style="transform-origin: 80px 76px;">
                      <g stroke="url(#goldMonstranceMob)" stroke-linecap="round">
                        <line x1="80" y1="26" x2="80" y2="126" stroke-width="2.2" />
                        <line x1="30" y1="76" x2="130" y2="76" stroke-width="2.2" />
                        <line x1="44" y1="40" x2="116" y2="112" stroke-width="2" />
                        <line x1="116" y1="40" x2="44" y2="112" stroke-width="2" />
                        <line x1="60" y1="30" x2="100" y2="122" stroke-width="1.4" opacity="0.85" />
                        <line x1="100" y1="30" x2="60" y2="122" stroke-width="1.4" opacity="0.85" />
                        <line x1="34" y1="56" x2="126" y2="96" stroke-width="1.4" opacity="0.85" />
                        <line x1="126" y1="56" x2="34" y2="96" stroke-width="1.4" opacity="0.85" />
                      </g>
                    </g>

                    <!-- Ornate Golden Halo Ring -->
                    <circle cx="80" cy="76" r="24" fill="none" stroke="url(#goldMonstranceMob)" stroke-width="3" />
                    <circle cx="80" cy="76" r="19.5" fill="none" stroke="#fff3c4" stroke-width="0.9" opacity="0.7" />

                    <!-- Sacred White Host (Living Center) -->
                    <circle cx="80" cy="76" r="16.5" fill="url(#hostGlowMob)" class="host-pulse" />
                    <path d="M80 68 V84 M74 74 H86" stroke="#d49e35" stroke-width="1.2" stroke-linecap="round" opacity="0.55" />

                    <!-- Stem, Node & Pedestal Base -->
                    <path d="M77 101 L76 168 L84 168 L83 101 Z" fill="url(#goldMonstranceMob)" />
                    <ellipse cx="80" cy="134" rx="9" ry="6" fill="url(#goldMonstranceMob)" />
                    <path d="M52 184 Q80 164 108 184 L112 190 H48 Z" fill="url(#goldMonstranceMob)" />
                  </svg>
                </div>

                <span
                  class="font-headline text-[10px] font-extrabold uppercase tracking-[0.2em] text-[#f3d078] block leading-none"
                >
                  Ante el Santísimo Vivo
                </span>
                <h3 class="font-headline text-xl font-extrabold tracking-tight leading-tight mt-1 text-white">
                  Petición de Oración
                </h3>
                <p class="text-[11px] text-white/75 italic mt-1 max-w-xs leading-snug">
                  «Presenten sus peticiones a Dios con oración y súplica.» — Flp 4, 6
                </p>
              </div>

              <!-- Desktop Full Sanctuary Adoration Column -->
              <div class="hidden md:flex flex-col items-center text-center relative z-10 h-full justify-between">
                <span
                  class="inline-flex items-center gap-1.5 px-3.5 py-1 rounded-[9999px] bg-[#d49e35]/15 border border-[#f3d078]/35 text-[#f3d078] font-headline text-[10px] font-extrabold uppercase tracking-widest"
                >
                  <span class="material-symbols-outlined text-xs">auto_awesome</span>
                  Ante el Santísimo Vivo
                </span>

                <!-- Living Eucharistic Monstrance (Custodia) -->
                <div class="relative my-3 w-48 h-56 flex items-center justify-center">
                  <!-- Breathing Eucharistic Light Halo -->
                  <div
                    aria-hidden="true"
                    class="monstrance-aura absolute top-4 w-44 h-44 rounded-[9999px]"
                  ></div>

                  <!-- Rising Prayer Incense Sparks -->
                  <span class="incense-spark" style="left: 34%; bottom: 24%; animation-delay: 0s;"></span>
                  <span class="incense-spark" style="left: 65%; bottom: 28%; animation-delay: 1.2s;"></span>
                  <span class="incense-spark" style="left: 48%; bottom: 18%; animation-delay: 2.3s;"></span>
                  <span class="incense-spark" style="left: 56%; bottom: 32%; animation-delay: 0.7s;"></span>

                  <svg
                    viewBox="0 0 180 220"
                    class="relative w-full h-full drop-shadow-[0_0_22px_rgba(243,208,120,0.5)]"
                    aria-hidden="true"
                  >
                    <defs>
                      <linearGradient id="goldMonstranceDesk" x1="0%" y1="0%" x2="100%" y2="100%">
                        <stop offset="0%" stop-color="#fff6cf" />
                        <stop offset="40%" stop-color="#ecc054" />
                        <stop offset="78%" stop-color="#c98e25" />
                        <stop offset="100%" stop-color="#986614" />
                      </linearGradient>
                      <radialGradient id="hostGlowDesk" cx="50%" cy="50%" r="50%">
                        <stop offset="0%" stop-color="#ffffff" />
                        <stop offset="70%" stop-color="#fffef8" />
                        <stop offset="100%" stop-color="#f6e3aa" />
                      </radialGradient>
                    </defs>

                    <!-- Crown Cross at Top -->
                    <path
                      d="M90 8 V28 M82 16 H98"
                      stroke="url(#goldMonstranceDesk)"
                      stroke-width="3"
                      stroke-linecap="round"
                    />
                    <circle cx="90" cy="16" r="2.2" fill="#fff7d6" />

                    <!-- Slowly Breathing / Shimmering Sunburst Rays -->
                    <g class="monstrance-rays-spin" style="transform-origin: 90px 88px;">
                      <!-- 8 Primary Long Rays -->
                      <g stroke="url(#goldMonstranceDesk)" stroke-linecap="round">
                        <line x1="90" y1="30" x2="90" y2="146" stroke-width="2.6" />
                        <line x1="32" y1="88" x2="148" y2="88" stroke-width="2.6" />
                        <line x1="49" y1="47" x2="131" y2="129" stroke-width="2.3" />
                        <line x1="131" y1="47" x2="49" y2="129" stroke-width="2.3" />
                      </g>
                      <!-- 16 Fine Secondary Rays -->
                      <g stroke="url(#goldMonstranceDesk)" stroke-linecap="round" opacity="0.82">
                        <line x1="68" y1="35" x2="112" y2="141" stroke-width="1.5" />
                        <line x1="112" y1="35" x2="68" y2="141" stroke-width="1.5" />
                        <line x1="37" y1="66" x2="143" y2="110" stroke-width="1.5" />
                        <line x1="143" y1="66" x2="37" y2="110" stroke-width="1.5" />
                        <line x1="79" y1="38" x2="101" y2="138" stroke-width="1" />
                        <line x1="101" y1="38" x2="79" y2="138" stroke-width="1" />
                        <line x1="40" y1="77" x2="140" y2="99" stroke-width="1" />
                        <line x1="140" y1="77" x2="40" y2="99" stroke-width="1" />
                      </g>
                    </g>

                    <!-- Golden Lunette (Viril) Frame -->
                    <circle cx="90" cy="88" r="28" fill="#103133" stroke="url(#goldMonstranceDesk)" stroke-width="3.4" />
                    <circle cx="90" cy="88" r="23.5" fill="none" stroke="#fff4c4" stroke-width="1" opacity="0.8" />

                    <!-- Sacred White Host (Living Eucharist) -->
                    <circle cx="90" cy="88" r="20" fill="url(#hostGlowDesk)" class="host-pulse" />
                    <!-- Subtle Embossed Cross on the Host -->
                    <path
                      d="M90 77 V99 M82 85 H98"
                      stroke="#d49e35"
                      stroke-width="1.3"
                      stroke-linecap="round"
                      opacity="0.48"
                    />

                    <!-- Sculpted Golden Stem, Node & Cathedral Base -->
                    <path d="M86.5 117 L85 186 L95 186 L93.5 117 Z" fill="url(#goldMonstranceDesk)" />
                    <ellipse cx="90" cy="150" rx="11" ry="7" fill="url(#goldMonstranceDesk)" />
                    <ellipse cx="90" cy="150" rx="6.5" ry="3.5" fill="#fff3c2" opacity="0.45" />
                    <path d="M56 202 Q90 179 124 202 L129 209 H51 Z" fill="url(#goldMonstranceDesk)" />
                    <rect x="47" y="209" width="86" height="4.5" rx="2.2" fill="url(#goldMonstranceDesk)" />
                  </svg>
                </div>

                <div class="space-y-3">
                  <h3 class="font-headline text-xl font-extrabold tracking-tight leading-snug text-white">
                    Él te escucha en vivo
                  </h3>
                  <blockquote
                    class="text-xs italic text-[#f3d078]/95 leading-relaxed px-2 border-l-2 border-[#d49e35] text-left"
                  >
                    «No se inquieten por nada; más bien, en toda ocasión, presenten sus peticiones a
                    Dios con oración y súplica.»
                    <span class="block not-italic font-headline text-[10px] font-bold uppercase tracking-wider text-white/70 mt-1">
                      Filipenses 4, 6
                    </span>
                  </blockquote>
                  <p class="text-[11px] text-white/75 leading-relaxed">
                    Cada intención es acogida con total confidencialidad y presentada ante Jesús
                    Eucaristía en nuestra comunidad.
                  </p>
                </div>

                <div
                  class="mt-4 pt-3 border-t border-white/12 w-full flex items-center justify-center gap-4 text-[10px] font-headline font-bold uppercase tracking-wider text-white/75"
                >
                  <span class="inline-flex items-center gap-1">
                    <span class="material-symbols-outlined text-xs text-[#f3d078]">lock</span>
                    Confidencial
                  </span>
                  <span class="inline-flex items-center gap-1">
                    <span class="material-symbols-outlined text-xs text-[#f3d078]">volunteer_activism</span>
                    Oración Viva
                  </span>
                </div>
              </div>
            </div>

            <!-- RIGHT / BOTTOM FORM PANEL -->
            <div class="flex-1 min-h-0 md:col-span-7 p-5 sm:p-7 pb-6 overflow-y-auto overscroll-contain md:max-h-[92dvh]">
              <transition name="fade" mode="out-in">
                <!-- Form View -->
                <form v-if="!isSubmitted" key="form" @submit.prevent="handleSubmit" class="space-y-4">
                  <div class="hidden md:block pr-8">
                    <span
                      class="font-headline text-[10px] font-extrabold uppercase tracking-widest text-[#d49e35] block"
                    >
                      Intercesión Comunitaria
                    </span>
                    <h4 class="font-headline text-2xl font-extrabold text-[#1b4d4f] tracking-tight mt-0.5">
                      Petición de Oración
                    </h4>
                  </div>

                  <p class="text-[#404848] text-xs sm:text-sm leading-relaxed">
                    Comparte tu intención con confianza. Nuestro equipo de intercesión orará por ti
                    y por los tuyos ante el Señor.
                  </p>

                  <div class="space-y-1">
                    <label
                      for="pName"
                      class="block font-headline font-bold text-[11px] text-[#1b4d4f] uppercase tracking-wider"
                    >
                      Tu Nombre <span class="text-[#ba1a1a]">*</span>
                    </label>
                    <input
                      id="pName"
                      v-model="requesterName"
                      type="text"
                      required
                      placeholder="Escribe tu nombre"
                      class="w-full bg-[#f6f9f8] focus:bg-white border-0 border-b-2 border-[#1b4d4f]/25 focus:border-[#1b4d4f] text-[#1c2424] placeholder:text-[#707979] text-sm py-2.5 px-3.5 rounded-t-xl smooth-transition focus:outline-none"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                    <div class="space-y-1">
                      <label
                        for="pEmail"
                        class="block font-headline font-bold text-[11px] text-[#1b4d4f] uppercase tracking-wider"
                      >
                        Email (Opcional)
                      </label>
                      <input
                        id="pEmail"
                        v-model="requesterEmail"
                        type="email"
                        placeholder="maria@ejemplo.com"
                        class="w-full bg-[#f6f9f8] focus:bg-white border-0 border-b-2 border-[#1b4d4f]/25 focus:border-[#1b4d4f] text-[#1c2424] placeholder:text-[#707979] text-sm py-2.5 px-3.5 rounded-t-xl smooth-transition focus:outline-none"
                      />
                    </div>
                    <div class="space-y-1">
                      <label
                        for="pPhone"
                        class="block font-headline font-bold text-[11px] text-[#1b4d4f] uppercase tracking-wider"
                      >
                        Teléfono (Opcional)
                      </label>
                      <input
                        id="pPhone"
                        v-model="requesterPhone"
                        type="tel"
                        placeholder="Ej. 3103748739"
                        class="w-full bg-[#f6f9f8] focus:bg-white border-0 border-b-2 border-[#1b4d4f]/25 focus:border-[#1b4d4f] text-[#1c2424] placeholder:text-[#707979] text-sm py-2.5 px-3.5 rounded-t-xl smooth-transition focus:outline-none"
                      />
                    </div>
                  </div>

                  <div class="space-y-1">
                    <label
                      for="pText"
                      class="block font-headline font-bold text-[11px] text-[#1b4d4f] uppercase tracking-wider"
                    >
                      Intención de Oración <span class="text-[#ba1a1a]">*</span>
                    </label>
                    <textarea
                      id="pText"
                      v-model="requestText"
                      required
                      rows="4"
                      placeholder="¿Por qué o por quién deseas que oremos?"
                      class="w-full bg-[#f6f9f8] focus:bg-white border-0 border-b-2 border-[#1b4d4f]/25 focus:border-[#1b4d4f] text-[#1c2424] placeholder:text-[#707979] text-sm py-2.5 px-3.5 rounded-t-xl smooth-transition focus:outline-none resize-none"
                    ></textarea>
                  </div>

                  <!-- Conditional Terms & Data Protection Consent -->
                  <div>
                    <label
                      v-if="requiresTerms"
                      class="flex items-start gap-2.5 p-3 rounded-2xl bg-[#f6f9f8] border border-[#1b4d4f]/20 cursor-pointer select-none smooth-transition hover:border-[#1b4d4f]/40"
                    >
                      <input
                        v-model="acceptedTerms"
                        type="checkbox"
                        class="mt-0.5 w-4 h-4 rounded border-[#1b4d4f]/40 text-[#1b4d4f] focus:ring-[#1b4d4f] cursor-pointer shrink-0 accent-[#1b4d4f]"
                      />
                      <span class="text-[11px] sm:text-xs text-[#323a3a] leading-relaxed">
                        Autorizo el tratamiento de mis datos y acepto los
                        <button
                          type="button"
                          @click.stop.prevent="openTermsModal"
                          class="text-[#007681] hover:text-[#1b4d4f] font-bold underline underline-offset-2 cursor-pointer"
                        >
                          Términos y Política de Datos
                        </button>
                        (Ley 1581 de 2012). <span class="text-[#ba1a1a]">*</span>
                      </span>
                    </label>

                    <p v-else class="text-[11px] text-[#707979] leading-relaxed px-1">
                      Envío sin datos de contacto. Si agregas correo o teléfono, deberás aceptar los
                      <button
                        type="button"
                        @click="openTermsModal"
                        class="text-[#007681] hover:text-[#1b4d4f] font-bold underline underline-offset-2 cursor-pointer"
                      >
                        Términos y Política de Datos
                      </button>.
                    </p>
                  </div>

                  <!-- Error Alert Box -->
                  <transition name="fade">
                    <div
                      v-if="petitionError"
                      class="p-3 bg-[#ba1a1a]/10 border border-[#ba1a1a]/20 text-[#ba1a1a] rounded-2xl text-xs font-semibold flex items-center gap-2 leading-tight"
                    >
                      <span class="material-symbols-outlined text-base shrink-0">error</span>
                      <span>{{ petitionError }}</span>
                    </div>
                  </transition>

                  <button
                    type="submit"
                    :disabled="isLoading || (requiresTerms && !acceptedTerms)"
                    class="w-full bg-[#d49e35] hover:bg-[#b88628] text-white py-3.5 px-6 rounded-[9999px] font-headline text-xs uppercase tracking-widest font-extrabold shadow-lg hover:shadow-[#d49e35]/30 smooth-transition active:scale-95 cursor-pointer disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2"
                  >
                    <span v-if="!isLoading">Enviar Petición</span>
                    <span
                      v-else
                      class="w-5 h-5 border-2 border-white/30 border-t-white rounded-[9999px] animate-spin"
                    ></span>
                    <span v-if="!isLoading" class="material-symbols-outlined text-base">send</span>
                  </button>
                </form>

                <!-- Success View -->
                <div v-else key="success" class="text-center py-6 space-y-4">
                  <div
                    class="w-16 h-16 rounded-[9999px] bg-[#eaf2f1] text-[#1b4d4f] flex items-center justify-center mx-auto shadow-sm"
                  >
                    <span class="material-symbols-outlined text-4xl text-[#d49e35]">auto_awesome</span>
                  </div>
                  <h4 class="font-headline text-xl font-extrabold text-[#1b4d4f]">
                    Intención Recibida
                  </h4>
                  <p class="text-[#404848] text-sm leading-relaxed">
                    Pondremos tu intención en manos del Señor en nuestra próxima cadena de intercesión
                    y ante el Santísimo Sacramento.
                  </p>
                  <div
                    class="p-4 rounded-2xl bg-[#eaf2f1]/70 border border-[#1b4d4f]/10 italic text-[#1b4d4f] font-garamond text-base"
                  >
                    "El Señor está cerca de todos los que lo invocan." — Salmo 145:18
                  </div>
                  <button
                    type="button"
                    @click="toggleModal"
                    class="w-full bg-[#1b4d4f] hover:bg-[#007681] text-white py-3 rounded-[9999px] font-headline text-xs uppercase tracking-widest font-extrabold smooth-transition active:scale-95 cursor-pointer"
                  >
                    Cerrar
                  </button>
                </div>
              </transition>
            </div>
          </div>
        </div>
      </transition>
    </Teleport>
  </div>
</template>

<style scoped>
.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.monstrance-aura {
  background: radial-gradient(
    circle,
    rgba(255, 244, 198, 0.58) 0%,
    rgba(232, 184, 75, 0.25) 45%,
    transparent 74%
  );
  filter: blur(14px);
  animation: eucharistBreathe 3.8s ease-in-out infinite;
}

.monstrance-ambient {
  animation: eucharistBreathe 5.2s ease-in-out infinite;
}

.monstrance-rays-spin {
  animation: raysSlowTurn 48s linear infinite;
}

.host-pulse {
  filter: drop-shadow(0 0 8px rgba(255, 248, 220, 0.95));
  animation: hostGlowPulse 3.4s ease-in-out infinite;
}

.incense-spark {
  position: absolute;
  width: 4px;
  height: 4px;
  border-radius: 9999px;
  background: radial-gradient(circle, #fff8dc 0%, #e8b84b 60%, transparent 100%);
  box-shadow: 0 0 8px rgba(243, 208, 120, 0.85);
  opacity: 0;
  animation: incenseRise 4.6s ease-in-out infinite;
}

@keyframes eucharistBreathe {
  0%,
  100% {
    opacity: 0.65;
    transform: scale(0.95);
  }
  50% {
    opacity: 1;
    transform: scale(1.08);
  }
}

@keyframes hostGlowPulse {
  0%,
  100% {
    filter: drop-shadow(0 0 6px rgba(255, 248, 220, 0.8));
  }
  50% {
    filter: drop-shadow(0 0 14px rgba(255, 250, 230, 1));
  }
}

@keyframes raysSlowTurn {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

@keyframes incenseRise {
  0% {
    transform: translateY(0) scale(0.6);
    opacity: 0;
  }
  25% {
    opacity: 0.85;
  }
  80% {
    opacity: 0.45;
  }
  100% {
    transform: translateY(-76px) scale(1.1);
    opacity: 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .monstrance-aura,
  .monstrance-ambient,
  .monstrance-rays-spin,
  .host-pulse,
  .incense-spark {
    animation: none;
  }
}
</style>
