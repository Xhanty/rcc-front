<script setup lang="ts">
import { ref } from 'vue'

const isSpiritActive = ref(false)

const toggleSpirit = () => {
  isSpiritActive.value = !isSpiritActive.value
}

const handleSpiritPointerEnter = (e: PointerEvent) => {
  if (e.pointerType === 'mouse') {
    isSpiritActive.value = true
  }
}

const handleSpiritPointerLeave = (e: PointerEvent) => {
  if (e.pointerType === 'mouse') {
    isSpiritActive.value = false
  }
}
</script>

<template>
  <section id="carisma" class="bg-[#1b4d4f] text-white py-16 lg:py-24 relative overflow-hidden font-jakarta">
    <!-- Decorative Kinetic Marquee Outlined Text -->
    <div
      aria-hidden="true"
      class="w-full overflow-hidden whitespace-nowrap opacity-25 select-none mb-10 -mt-6 pointer-events-none"
    >
      <div class="animate-marquee-slow">
        <span
          class="font-headline font-black text-6xl sm:text-8xl lg:text-9xl outline-marquee tracking-tighter uppercase pr-10"
        >
          EFUSIÓN • PENTECOSTÉS HOY • CARISMAS • FE VIVA •
        </span>
        <span
          class="font-headline font-black text-6xl sm:text-8xl lg:text-9xl outline-marquee tracking-tighter uppercase pr-10"
        >
          EFUSIÓN • PENTECOSTÉS HOY • CARISMAS • FE VIVA •
        </span>
      </div>
    </div>

    <div class="max-w-[1400px] mx-auto px-6 lg:px-10 relative z-10">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
        <!-- Left: Big Editorial Headline & Charismatic Focus -->
        <div v-reveal="{ direction: 'left', delay: 80 }" class="lg:col-span-5 space-y-6">
          <div
            class="inline-flex items-center gap-2 px-4 py-1.5 rounded-[9999px] bg-white/10 border border-white/20 text-[#99f0fc] font-headline text-xs font-bold uppercase tracking-widest"
          >
            <span class="material-symbols-outlined text-sm">local_fire_department</span>
            Espiritualidad &amp; Carisma
          </div>

          <h2
            class="font-headline font-extrabold text-3xl sm:text-5xl lg:text-6xl text-white uppercase tracking-tight leading-[1.08]"
          >
            El Bautismo en el Espíritu
          </h2>

          <blockquote
            class="text-xl sm:text-2xl font-semibold text-[#99f0fc] leading-snug border-l-4 border-[#d49e35] pl-5 my-4"
          >
            "Ser antorchas vivas del amor de Dios en medio del mundo."
          </blockquote>

          <p class="text-white/85 text-base sm:text-lg leading-relaxed font-normal text-justify">
            La esencia de nuestra comunidad es la Efusión del Espíritu Santo: reactivar con fervor
            renovado las gracias de nuestro bautismo, promoviendo una alabanza jubilosa, amor
            ferviente a las Sagradas Escrituras y fraternidad activa.
          </p>

          <div class="pt-4 flex flex-wrap gap-4">
            <div
              class="bg-[#003638] border border-white/10 rounded-2xl p-5 flex-1 min-w-[210px] hover:border-[#d49e35]/40 smooth-transition"
            >
              <div
                class="flex items-center gap-2 text-[#99f0fc] font-headline font-bold text-sm mb-1.5 uppercase tracking-wide"
              >
                <span class="material-symbols-outlined text-base">auto_awesome</span>
                Pentecostés Hoy
              </div>
              <p class="text-xs text-white/75 leading-relaxed text-justify">
                El Espíritu Santo continúa actuando en nuestras vidas cotidianas con el mismo poder
                transformador de los Hechos.
              </p>
            </div>

            <div
              class="bg-[#003638] border border-white/10 rounded-2xl p-5 flex-1 min-w-[210px] hover:border-[#d49e35]/40 smooth-transition"
            >
              <div
                class="flex items-center gap-2 text-[#99f0fc] font-headline font-bold text-sm mb-1.5 uppercase tracking-wide"
              >
                <span class="material-symbols-outlined text-base">record_voice_over</span>
                Dones &amp; Carismas
              </div>
              <p class="text-xs text-white/75 leading-relaxed text-justify">
                Evangelización moderna, oración compartida, acogida cálida y servicio desinteresado
                para bien de la Iglesia.
              </p>
            </div>
          </div>
        </div>

        <!-- Right: Editorial Diptych — Biblical Root (Baptism Interactive) + Real Community Today (Pentecostés Hoy) -->
        <div v-reveal="{ direction: 'right', delay: 140 }" class="lg:col-span-7 flex justify-center">
          <div class="relative w-full">
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-4 sm:gap-5 items-center">
              <!-- Panel 1: Interactive Baptism of Jesus ("Descent of the Holy Spirit" on hover / touch) -->
              <div class="sm:col-span-6 relative">
                <div
                  role="button"
                  tabindex="0"
                  :aria-pressed="isSpiritActive"
                  aria-label="El Bautismo en el Espíritu — Pasa el cursor o toca para ver el descenso del Espíritu Santo"
                  @pointerenter="handleSpiritPointerEnter"
                  @pointerleave="handleSpiritPointerLeave"
                  @click="toggleSpirit"
                  @keydown.enter.prevent="toggleSpirit"
                  @keydown.space.prevent="toggleSpirit"
                  :class="[
                    'relative rounded-3xl overflow-hidden shadow-2xl border-2 sm:border-[3px] aspect-[3/4] cursor-pointer select-none transition-all duration-700 bg-[#0f2c2e]',
                    isSpiritActive
                      ? 'border-[#f3d078]/85 shadow-[#d49e35]/35'
                      : 'border-white/20'
                  ]"
                >
                  <!-- Base Painting: Saint John Baptizing Jesus in the Jordan -->
                  <img
                    src="/img/bautismo-espiritu.jpg"
                    alt="San Juan Bautista bautizando a Jesús en el río Jordán"
                    :class="[
                      'w-full h-full object-cover object-center transition-all duration-1000 ease-out',
                      isSpiritActive
                        ? 'brightness-[1.16] saturate-[1.22] scale-[1.04]'
                        : 'brightness-[0.88] contrast-105 scale-100'
                    ]"
                  />

                  <!-- Layer 1: Heavenly Golden Shafts of Light Pouring Down from Heaven -->
                  <div
                    aria-hidden="true"
                    :class="[
                      'spirit-rays absolute inset-0 pointer-events-none mix-blend-screen transition-all duration-1000 ease-out',
                      isSpiritActive ? 'spirit-rays--active' : ''
                    ]"
                  ></div>

                  <!-- Layer 2: Warm Radiant Illumination Bloom over Jesus & the Water -->
                  <div
                    aria-hidden="true"
                    :class="[
                      'absolute inset-0 pointer-events-none transition-opacity duration-1000 ease-out',
                      isSpiritActive ? 'opacity-100' : 'opacity-0'
                    ]"
                    style="
                      background: radial-gradient(
                        ellipse 60% 55% at 50% 42%,
                        rgba(255, 232, 163, 0.34) 0%,
                        rgba(212, 158, 53, 0.16) 48%,
                        transparent 80%
                      );
                    "
                  ></div>

                  <!-- Layer 3: Descending Luminous White Dove (Holy Spirit) -->
                  <div
                    aria-hidden="true"
                    :class="[
                      'absolute top-[7%] left-1/2 -translate-x-1/2 z-20 pointer-events-none transition-all duration-1000 ease-out flex items-center justify-center',
                      isSpiritActive
                        ? 'translate-y-0 scale-100 opacity-100'
                        : '-translate-y-10 scale-75 opacity-0'
                    ]"
                  >
                    <div
                      class="absolute w-28 h-28 rounded-[9999px] bg-[#ffe7a3]/65 blur-2xl animate-pulse"
                    ></div>
                    <svg
                      viewBox="0 0 120 90"
                      fill="none"
                      class="relative w-20 sm:w-24 h-auto drop-shadow-[0_0_18px_rgba(255,244,204,0.95)]"
                    >
                      <path
                        d="M60 44 C52 28, 30 14, 10 18 C22 29, 32 38, 44 46 C30 48, 22 56, 18 66 C34 62, 47 57, 56 54 L60 72 L64 54 C73 57, 86 62, 102 66 C98 56, 90 48, 76 46 C88 38, 98 29, 110 18 C90 14, 68 28, 60 44 Z"
                        fill="url(#doveLightGrad)"
                      />
                      <circle cx="60" cy="49" r="5.5" fill="#fffdf5" />
                      <defs>
                        <linearGradient id="doveLightGrad" x1="60" y1="14" x2="60" y2="72" gradientUnits="userSpaceOnUse">
                          <stop offset="0%" stop-color="#ffffff" />
                          <stop offset="65%" stop-color="#fff6d6" />
                          <stop offset="100%" stop-color="#f3d078" />
                        </linearGradient>
                      </defs>
                    </svg>
                  </div>

                  <!-- Layer 4: Soft Descending Golden Light Motes -->
                  <div
                    aria-hidden="true"
                    :class="[
                      'absolute inset-0 pointer-events-none z-10 transition-opacity duration-700',
                      isSpiritActive ? 'opacity-100' : 'opacity-0'
                    ]"
                  >
                    <span class="spirit-mote left-[38%] top-[18%]" style="animation-delay: 0s;"></span>
                    <span class="spirit-mote left-[52%] top-[12%]" style="animation-delay: 0.4s;"></span>
                    <span class="spirit-mote left-[62%] top-[22%]" style="animation-delay: 0.8s;"></span>
                    <span class="spirit-mote left-[45%] top-[30%]" style="animation-delay: 1.2s;"></span>
                    <span class="spirit-mote left-[57%] top-[35%]" style="animation-delay: 1.6s;"></span>
                  </div>

                  <!-- Bottom Interactive Caption Pill -->
                  <div class="absolute bottom-3.5 left-3.5 right-3.5 z-20 pointer-events-none">
                    <div
                      :class="[
                        'inline-flex items-center gap-2 px-3 py-1.5 rounded-[9999px] backdrop-blur-md border text-[10px] sm:text-[11px] font-headline font-bold tracking-wide transition-all duration-500 shadow-lg max-w-full',
                        isSpiritActive
                          ? 'bg-[#1b4d4f]/88 border-[#f3d078]/65 text-[#f3d078]'
                          : 'bg-[#0e2a2c]/78 border-white/20 text-white/90'
                      ]"
                    >
                      <span
                        class="material-symbols-outlined text-sm shrink-0"
                        style="font-variation-settings: 'FILL' 1;"
                      >
                        {{ isSpiritActive ? 'auto_awesome' : 'touch_app' }}
                      </span>
                      <span class="truncate">
                        {{
                          isSpiritActive
                            ? '«Este es mi Hijo muy amado» — Mt 3, 17'
                            : 'Toca o pasa el cursor · Ver Efusión'
                        }}
                      </span>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Panel 2: Real Community Photo ("Pentecostés Hoy en Resucitados") -->
              <div class="sm:col-span-6 sm:mt-8 relative">
                <div
                  :class="[
                    'relative rounded-3xl overflow-hidden shadow-2xl border-2 aspect-[3/4] bg-[#0f2c2e] transition-all duration-700',
                    isSpiritActive
                      ? 'border-[#f3d078]/75 shadow-[#d49e35]/25'
                      : 'border-white/20'
                  ]"
                >
                  <img
                    src="/img/efusion-comunidad.jpg"
                    alt="Hermanos de Resucitados RCC arrodillados en oración recibiendo la Efusión del Espíritu Santo"
                    class="w-full h-full object-cover object-center transition-transform duration-700 hover:scale-105"
                  />
                  <div
                    aria-hidden="true"
                    class="pointer-events-none absolute inset-x-0 bottom-0 h-28 bg-gradient-to-t from-[#0d2729]/90 via-[#0d2729]/35 to-transparent"
                  ></div>
                  <div class="absolute bottom-3.5 left-3.5 right-3.5 pointer-events-none">
                    <span
                      class="inline-flex items-center gap-1.5 px-3 py-1 rounded-[9999px] bg-[#0d2729]/80 backdrop-blur-md border border-[#f3d078]/40 text-[#f3d078] font-headline text-[10px] font-extrabold uppercase tracking-wider shadow-md"
                    >
                      <span class="material-symbols-outlined text-xs">local_fire_department</span>
                      Pentecostés Hoy
                    </span>
                    <p class="text-[11px] text-white/90 font-medium mt-1.5 leading-snug drop-shadow">
                      El mismo Espíritu vivo en nuestra comunidad
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Circular Highlight Stamp cleanly positioned at top-right so it never covers either caption -->
            <div
              :class="[
                'absolute -top-4 -right-2 sm:-top-5 sm:-right-5 bg-[#d49e35] text-[#1b1c1c] w-20 h-20 sm:w-24 sm:h-24 rounded-[9999px] flex flex-col items-center justify-center p-2 text-center shadow-xl smooth-transition font-headline font-black text-[9px] sm:text-[10px] uppercase tracking-tight leading-tight select-none pointer-events-none z-30',
                isSpiritActive ? 'rotate-0 scale-105 shadow-[#d49e35]/40' : 'rotate-6'
              ]"
            >
              <span>FUEGO</span>
              <span class="text-[7px] sm:text-[8px] font-bold tracking-widest">ESPÍRITU</span>
              <span>SANTO</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.spirit-rays {
  background:
    conic-gradient(
      from 162deg at 50% -6%,
      transparent 0deg,
      rgba(255, 241, 194, 0.55) 10deg,
      rgba(255, 255, 240, 0.72) 18deg,
      rgba(243, 208, 120, 0.45) 26deg,
      transparent 38deg
    ),
    radial-gradient(
      ellipse 70% 35% at 50% 0%,
      rgba(255, 247, 214, 0.85) 0%,
      rgba(212, 158, 53, 0.35) 55%,
      transparent 100%
    );
  clip-path: inset(0 0 100% 0);
  opacity: 0;
}

.spirit-rays--active {
  clip-path: inset(0 0 0% 0);
  opacity: 1;
}

.spirit-mote {
  position: absolute;
  width: 5px;
  height: 5px;
  border-radius: 9999px;
  background: #fff6d6;
  box-shadow: 0 0 10px 2px rgba(243, 208, 120, 0.9);
  animation: spiritFall 2.8s ease-in infinite;
}

@keyframes spiritFall {
  0% {
    transform: translateY(0) scale(0.7);
    opacity: 0;
  }
  25% {
    opacity: 0.95;
  }
  100% {
    transform: translateY(150px) scale(1.1);
    opacity: 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .spirit-mote {
    animation: none;
    opacity: 0.5;
  }
}
</style>
