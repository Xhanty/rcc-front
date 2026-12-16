<script setup lang="ts">
import { ref } from 'vue'

const candleLit = ref(false)

const toggleCandle = () => {
  candleLit.value = !candleLit.value
}

// Gentle falling rose petals that drift softly in the golden sunlight when the candle is lit
const fallingPetals = [
  { id: 'p1', left: '16%', delay: '0s', duration: '7.5s', size: '11px', tone: 'blush' },
  { id: 'p2', left: '34%', delay: '1.8s', duration: '8.6s', size: '9px', tone: 'ivory' },
  { id: 'p3', left: '66%', delay: '0.9s', duration: '8.2s', size: '10px', tone: 'blush' },
  { id: 'p4', left: '84%', delay: '2.7s', duration: '7.8s', size: '11px', tone: 'ivory' },
  { id: 'p5', left: '24%', delay: '4.1s', duration: '9.0s', size: '9px', tone: 'ivory' },
  { id: 'p6', left: '76%', delay: '3.4s', duration: '8.4s', size: '10px', tone: 'blush' },
  { id: 'p7', left: '50%', delay: '5.2s', duration: '9.2s', size: '8px', tone: 'blush' }
]
// Exact coordinates of the 6 votive candle wicks in the 2:3 /img/gruta-maria.jpg
const votiveCandles = [
  { id: 'lt1', left: '9.5%', bottom: '37.2%', size: 'sm', delay: '0s' },
  { id: 'lt2', left: '16.0%', bottom: '39.0%', size: 'md', delay: '0.2s' },
  { id: 'lb1', left: '9.5%', bottom: '23.1%', size: 'sm', delay: '0.35s' },
  { id: 'lb2', left: '13.7%', bottom: '25.1%', size: 'md', delay: '0.12s' },
  { id: 'rb1', left: '82.0%', bottom: '19.0%', size: 'sm', delay: '0.28s' },
  { id: 'rb2', left: '90.0%', bottom: '21.8%', size: 'md', delay: '0.45s' }
]

const marianPillars = [
  {
    icon: 'volunteer_activism',
    title: 'Intercesión y Koinonía',
    verse: 'Hechos 1, 14',
    description:
      'En el Cenáculo sostuvo a los apóstoles con su oración unánime y su presencia maternal, preparando el corazón de la primera comunidad para Pentecostés.'
  },
  {
    icon: 'diversity_1',
    title: 'Acogida y Servicio Atento',
    verse: 'Lucas 1, 39 · Juan 2, 5',
    description:
      'Salió presurosa a servir a su prima Isabel y en las bodas de Caná percibió la necesidad antes que nadie, dejándonos la regla de oro de todo servidor: «Hagan lo que Él les diga».'
  },
  {
    icon: 'favorite',
    title: 'Fidelidad y Pastoreo',
    verse: 'Juan 19, 25-27',
    description:
      'Permaneció de pie junto a la Cruz cuando casi todos habían huido, recibiendo de Jesús la misión de acompañar y cuidar a la nueva familia de la Iglesia.'
  }
]
</script>

<template>
  <section
    class="relative overflow-hidden bg-gradient-to-b from-[#0e2d2f] via-[#154143] to-[#0d292b] py-20 sm:py-24 lg:py-28 px-4 sm:px-6 lg:px-10 font-jakarta text-white"
  >
    <!-- Ambient sanctuary candlelight & celestial radial glows -->
    <div
      class="pointer-events-none absolute -top-28 left-1/4 w-[560px] h-[560px] rounded-[9999px] bg-[#d4a238]/12 blur-[120px]"
      aria-hidden="true"
    ></div>
    <div
      class="pointer-events-none absolute -bottom-32 right-1/5 w-[480px] h-[480px] rounded-[9999px] bg-[#007681]/20 blur-[120px]"
      aria-hidden="true"
    ></div>

    <!-- Subtle top & bottom ornamental golden hairlines -->
    <div
      class="pointer-events-none absolute inset-x-0 top-0 h-px bg-gradient-to-r from-transparent via-[#e4b856]/45 to-transparent"
      aria-hidden="true"
    ></div>
    <div
      class="pointer-events-none absolute inset-x-0 bottom-0 h-px bg-gradient-to-r from-transparent via-[#e4b856]/35 to-transparent"
      aria-hidden="true"
    ></div>

    <div class="relative z-10 max-w-[1380px] mx-auto">
      <!-- Top Centered Sanctuary Emblem -->
      <div v-reveal="{ direction: 'up', delay: 40 }" class="text-center max-w-3xl mx-auto mb-12 lg:mb-16">
        <span
          class="inline-flex items-center gap-2 px-4 py-1.5 rounded-[9999px] bg-[#d4a238]/15 border border-[#e4b856]/35 text-[#f0ca72] font-headline text-[11px] font-bold uppercase tracking-[0.2em] mb-4"
        >
          <span class="material-symbols-outlined text-sm">auto_awesome</span>
          Gruta Mariana · Corazón del Cenáculo
        </span>
        <h2
          class="font-headline text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight uppercase leading-[1.08] text-white"
        >
          María, Madre y Modelo de <span class="text-[#e4b856]">Todo Servicio</span>
        </h2>
        <p class="mt-4 text-white/75 text-base sm:text-lg leading-relaxed">
          ¿Por qué nuestra Madre ocupa un lugar especial entre los ministerios? Porque antes de
          cualquier estructura, ella ya vivía la esencia de servir por amor.
        </p>
      </div>

      <!-- Main Sanctuary Layout: Grand Arched Grotto (Left 6 cols) + Pastoral Reflection (Right 6 cols) -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-center">
        <!-- LEFT COLUMN: Grand Sacred Arch Grotto Niche (Natural brightness, still & serene; candles & flowers ignite on button click) -->
        <div
          v-reveal="{ direction: 'left', delay: 100 }"
          class="lg:col-span-6 flex flex-col items-center"
        >
          <div
            class="grotto-shrine relative w-full max-w-[540px] select-none"
            :class="{ 'is-lit': candleLit }"
          >
            <!-- Outer atmospheric golden halo behind the arch -->
            <div
              class="grotto-aura pointer-events-none absolute -inset-5 rounded-t-[9999px] rounded-b-[2.75rem] transition-opacity duration-1000"
              aria-hidden="true"
            ></div>

            <!-- Carved Stone & Gold Arch Frame -->
            <div
              class="relative p-3 sm:p-3.5 rounded-t-[9999px] rounded-b-[2.5rem] bg-gradient-to-b from-[#e4b856]/50 via-[#d4a238]/22 to-[#0a2123]/90 shadow-[0_32px_90px_rgba(0,0,0,0.58)] border border-[#e4b856]/40"
            >
              <!-- Inner recessed niche (exact 2:3 proportion so nothing is cropped) -->
              <div
                class="relative overflow-hidden rounded-t-[9999px] rounded-b-[2rem] aspect-[2/3] bg-[#0a2123]"
              >
                <!-- Layer 1 (Resting): Original photorealistic portrait of Mary in the stone grotto -->
                <img
                  src="/img/gruta-maria.jpg?v=2"
                  alt="Nuestra Señora, Madre de la Iglesia, en su gruta de piedra rodeada de flores y velas"
                  class="w-full h-full object-cover object-center"
                />

                <!-- Layer 2 (Activated): Pixel-aligned photorealistic edition with blooming roses, lilies & warmer candlelight -->
                <img
                  src="/img/gruta-maria-florecida.jpg?v=2"
                  alt=""
                  aria-hidden="true"
                  class="pointer-events-none absolute inset-0 w-full h-full object-cover object-center transition-opacity duration-[1200ms] ease-out"
                  :class="candleLit ? 'opacity-100' : 'opacity-0'"
                />

                <!-- Delicate falling rose petals drifting slowly through the sunlit grotto -->
                <div
                  aria-hidden="true"
                  class="pointer-events-none absolute inset-0 overflow-hidden transition-opacity duration-1000"
                  :class="candleLit ? 'opacity-100' : 'opacity-0'"
                >
                  <span
                    v-for="petal in fallingPetals"
                    :key="petal.id"
                    class="rose-petal"
                    :class="petal.tone === 'blush' ? 'rose-petal--blush' : 'rose-petal--ivory'"
                    :style="{
                      left: petal.left,
                      width: petal.size,
                      height: petal.size,
                      animationDelay: petal.delay,
                      animationDuration: petal.duration
                    }"
                  ></span>
                </div>

                <!-- Diagonal heavenly light beam (gently breathes when candle is lit) -->
                <div class="grotto-sunbeam pointer-events-none absolute inset-0" aria-hidden="true"></div>

                <!-- Warm golden candlelight glow when button is activated -->
                <div class="grotto-candlelight pointer-events-none absolute inset-0" aria-hidden="true"></div>

                <!-- Animated warm flickering candle flames (ignite cleanly when button is clicked) -->
                <div class="pointer-events-none absolute inset-0" aria-hidden="true">
                  <div
                    v-for="candle in votiveCandles"
                    :key="candle.id"
                    class="absolute -translate-x-1/2 translate-y-1/2 transition-all duration-700"
                    :class="candleLit ? 'opacity-100 scale-100' : 'opacity-0 scale-50'"
                    :style="{ left: candle.left, bottom: candle.bottom }"
                  >
                    <span
                      class="candle-halo block rounded-[9999px]"
                      :class="candle.size === 'md' ? 'w-14 h-14' : 'w-11 h-11'"
                      :style="{ animationDelay: candle.delay }"
                    ></span>
                    <span
                      class="candle-flame block"
                      :class="candle.size === 'md' ? 'w-2.5 h-4' : 'w-2 h-3'"
                      :style="{ animationDelay: candle.delay }"
                    ></span>
                  </div>
                </div>

                <!-- Subtle bottom vignette & inscribed plaque -->
                <div
                  class="pointer-events-none absolute inset-x-0 bottom-0 h-24 bg-gradient-to-t from-[#091e20]/85 via-[#091e20]/25 to-transparent"
                ></div>
                <div class="absolute inset-x-4 bottom-4 flex items-center justify-center">
                  <span
                    class="inline-flex items-center gap-2 px-4 py-1.5 rounded-[9999px] bg-[#0b2325]/82 backdrop-blur-md border border-[#e4b856]/40 text-[#f5d588] text-[11px] font-headline font-bold uppercase tracking-widest shadow-lg"
                  >
                    <span class="material-symbols-outlined text-sm text-[#e4b856]">
                      {{ candleLit ? 'local_fire_department' : 'spa' }}
                    </span>
                    {{ candleLit ? '«Hagan lo que Él les diga» · Jn 2, 5' : 'Madre de los Servidores · Hch 1, 14' }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          <!-- Interactive Candlelight Action under the Grotto -->
          <div class="mt-6 flex flex-col items-center text-center max-w-md">
            <button
              type="button"
              @click="toggleCandle"
              :aria-pressed="candleLit"
              class="inline-flex items-center gap-2.5 px-7 py-3.5 rounded-[9999px] text-xs font-headline font-extrabold uppercase tracking-widest transition-all duration-300 border cursor-pointer"
              :class="
                candleLit
                  ? 'bg-[#d4a238] text-[#0e2d2f] border-[#f0ca72] shadow-[0_0_28px_rgba(212,162,56,0.48)]'
                  : 'bg-white/10 text-[#f5d588] border-[#e4b856]/40 hover:bg-[#d4a238]/20'
              "
            >
              <span class="material-symbols-outlined text-base">
                {{ candleLit ? 'local_fire_department' : 'flare' }}
              </span>
              {{ candleLit ? 'Velitas encendidas · Rosas para María' : 'Encender una velita a María' }}
            </button>

            <transition
              enter-active-class="transition duration-500 ease-out"
              enter-from-class="opacity-0 -translate-y-1"
              enter-to-class="opacity-100 translate-y-0"
              leave-active-class="transition duration-300 ease-in"
              leave-from-class="opacity-100 translate-y-0"
              leave-to-class="opacity-0 -translate-y-1"
            >
              <p
                v-if="candleLit"
                class="mt-3 text-xs sm:text-sm italic text-[#f5d588]/95 leading-relaxed px-2"
              >
                «Madre buena, ponemos en tus manos nuestro servicio y nuestra comunidad; enséñanos a
                amar y servir como tú a tu Hijo Jesús.»
              </p>
            </transition>
          </div>
        </div>

        <!-- RIGHT COLUMN: Biblical Meaning & Connection to Ministries -->
        <div
          v-reveal="{ direction: 'right', delay: 160 }"
          class="lg:col-span-6 flex flex-col justify-center"
        >
          <!-- Scripture Callout -->
          <blockquote
            class="relative pl-5 sm:pl-6 py-4 pr-5 rounded-2xl bg-white/[0.06] border border-white/10 border-l-4 border-l-[#e4b856] mb-7"
          >
            <p class="text-white/95 text-base sm:text-lg italic leading-relaxed font-medium">
              «Todos ellos perseveraban en la oración, con un mismo espíritu, en compañía de algunas
              mujeres, de <span class="text-[#f0ca72] font-semibold not-italic">María, la madre de Jesús</span>,
              y de sus hermanos.»
            </p>
            <footer class="mt-2 text-xs font-headline font-bold uppercase tracking-widest text-[#e4b856]">
              Hechos de los Apóstoles 1, 14
            </footer>
          </blockquote>

          <!-- Narrative Explanation -->
          <div class="space-y-4 text-white/85 text-sm sm:text-base leading-relaxed mb-8">
            <p>
              En la Biblia, el primer ministerio formal de la Iglesia nació en Jerusalén cuando los
              apóstoles instituyeron el servicio (<em class="text-[#f5d588]">diakonía</em>) para
              cuidar a la comunidad (<strong class="text-white font-semibold">Hechos 6, 1-6</strong>),
              siguiendo el ejemplo de Jesús, quien
              <span class="text-white font-medium">«no vino a ser servido, sino a servir»</span>
              (Mc 10, 45).
            </p>
            <p>
              Pero antes de cualquier cargo o ministerio organizado,
              <strong class="text-white font-semibold">María ya estaba en el corazón del Cenáculo</strong>.
              Con su humilde <em class="text-[#f5d588]">«He aquí la esclava del Señor»</em> (Lc 1, 38),
              ella inauguró el espíritu de todo servicio cristiano: orar sin cansancio, estar atenta
              al que necesita y llevar siempre a los hermanos hacia Cristo.
            </p>
          </div>

          <!-- 3 Marian Pillars of Ministry -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8">
            <div
              v-for="(pillar, idx) in marianPillars"
              :key="pillar.title"
              v-reveal="{ direction: 'up', delay: 200 + idx * 80 }"
              class="rounded-2xl p-4 sm:p-5 bg-white/[0.06] border border-white/10 hover:border-[#e4b856]/40 hover:bg-white/[0.09] transition-all duration-300 flex flex-col"
            >
              <div class="flex items-center justify-between gap-2 mb-3">
                <div
                  class="w-10 h-10 rounded-xl bg-[#d4a238]/15 border border-[#e4b856]/30 flex items-center justify-center text-[#f0ca72] shrink-0"
                >
                  <span class="material-symbols-outlined text-xl">{{ pillar.icon }}</span>
                </div>
                <span
                  class="text-[10px] font-headline font-bold uppercase tracking-wider text-[#e4b856]/90 text-right"
                >
                  {{ pillar.verse }}
                </span>
              </div>
              <h3 class="font-headline font-bold text-white text-sm sm:text-base mb-1.5 leading-snug">
                {{ pillar.title }}
              </h3>
              <p class="text-white/75 text-xs sm:text-[13px] leading-relaxed">
                {{ pillar.description }}
              </p>
            </div>
          </div>

          <!-- Closing Footer Note -->
          <div class="pt-5 border-t border-white/12">
            <p class="text-xs sm:text-sm text-white/80 leading-relaxed">
              Cada ministerio en Resucitados —música, acogida, intercesión, pastoreo y koinonía—
              camina bajo el amparo de nuestra Madre, que siempre nos señala a Jesús.
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* Outer grotto aura */
.grotto-aura {
  background: radial-gradient(
    ellipse at 50% 44%,
    rgba(228, 184, 86, 0.36) 0%,
    rgba(212, 162, 56, 0.14) 46%,
    transparent 74%
  );
  filter: blur(24px);
  opacity: 0.48;
}

.grotto-shrine.is-lit .grotto-aura {
  opacity: 1;
}

/* Delicate organic falling rose petals */
.rose-petal {
  position: absolute;
  top: -16px;
  border-radius: 75% 25% 70% 30% / 65% 35% 65% 35%;
  opacity: 0;
  animation-name: petalDrift;
  animation-timing-function: ease-in-out;
  animation-iteration-count: infinite;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
}

.rose-petal--blush {
  background: radial-gradient(circle at 35% 30%, #ffeef0 0%, #f5b8c2 60%, #de8696 100%);
}

.rose-petal--ivory {
  background: radial-gradient(circle at 35% 30%, #ffffff 0%, #fbf3e2 65%, #e6d2ae 100%);
}

/* Heavenly light beam & warm candlelight */
.grotto-sunbeam {
  background: linear-gradient(
    138deg,
    rgba(255, 236, 179, 0.3) 0%,
    rgba(228, 184, 86, 0.14) 28%,
    transparent 58%
  );
  opacity: 0;
  transition: opacity 1s ease;
}

.grotto-shrine.is-lit .grotto-sunbeam {
  opacity: 0.9;
  animation: sunbeamBreathe 5s ease-in-out infinite;
}

.grotto-candlelight {
  background: radial-gradient(
    ellipse at 50% 94%,
    rgba(255, 196, 86, 0.36) 0%,
    rgba(212, 162, 56, 0.14) 38%,
    transparent 70%
  );
  opacity: 0;
  transition: opacity 1s ease;
}

.grotto-shrine.is-lit .grotto-candlelight {
  opacity: 1;
  animation: candleAmbient 3.4s ease-in-out infinite;
}

/* Warm flickering votive candle flames */
.candle-halo {
  background: radial-gradient(
    circle,
    rgba(255, 224, 130, 0.72) 0%,
    rgba(255, 178, 56, 0.32) 45%,
    transparent 74%
  );
  filter: blur(3px);
  animation: flameFlicker 2.2s ease-in-out infinite;
}

.candle-flame {
  position: absolute;
  left: 50%;
  top: 44%;
  transform: translate(-50%, -50%);
  border-radius: 50% 50% 45% 45% / 65% 65% 35% 35%;
  background: radial-gradient(circle at 50% 65%, #ffffff 0%, #ffe694 42%, #ff9d2e 85%, transparent 100%);
  box-shadow: 0 0 10px 2px rgba(255, 196, 70, 0.9);
  animation: flameFlicker 1.9s ease-in-out infinite;
}

/* Blooming Marian Flowers (roses & lilies) */
.marian-bloom {
  opacity: 0;
  transform: translate(-50%, 50%) scale(0.15) rotate(calc(var(--bloom-rotate, 0deg) - 24deg));
  transition:
    transform 0.95s cubic-bezier(0.22, 1.28, 0.36, 1),
    opacity 0.65s ease-out;
}

.marian-bloom.is-bloomed {
  opacity: 0.96;
  transform: translate(-50%, 50%) scale(var(--bloom-scale, 1)) rotate(var(--bloom-rotate, 0deg));
}

@keyframes petalDrift {
  0% {
    transform: translate3d(0, 0, 0) rotate(0deg);
    opacity: 0;
  }
  12% {
    opacity: 0.85;
  }
  50% {
    transform: translate3d(18px, 260px, 0) rotate(145deg);
    opacity: 0.78;
  }
  85% {
    opacity: 0.65;
  }
  100% {
    transform: translate3d(-12px, 540px, 0) rotate(290deg);
    opacity: 0;
  }
}

@keyframes sunbeamBreathe {
  0%,
  100% {
    opacity: 0.72;
  }
  50% {
    opacity: 1;
  }
}

@keyframes flameFlicker {
  0%,
  100% {
    transform: translate(-50%, -50%) scale(0.95, 0.96);
    opacity: 0.9;
  }
  35% {
    transform: translate(-50%, -52%) scale(1.06, 1.1);
    opacity: 1;
  }
  70% {
    transform: translate(-50%, -49%) scale(0.98, 1.02);
    opacity: 0.94;
  }
}

@keyframes candleAmbient {
  0%,
  100% {
    opacity: 0.86;
  }
  50% {
    opacity: 1;
  }
}

@media (prefers-reduced-motion: reduce) {
  .rose-petal,
  .grotto-shrine.is-lit .grotto-sunbeam,
  .candle-halo,
  .candle-flame,
  .grotto-shrine.is-lit .grotto-candlelight {
    animation: none;
  }
}
</style>
