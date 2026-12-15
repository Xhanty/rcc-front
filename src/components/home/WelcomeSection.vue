<script setup lang="ts">
import { ref } from 'vue'

const isJourneyActive = ref(false)

const toggleJourney = () => {
  isJourneyActive.value = !isJourneyActive.value
}

const handleJourneyPointerEnter = (e: PointerEvent) => {
  if (e.pointerType === 'mouse') {
    isJourneyActive.value = true
  }
}

const handleJourneyPointerLeave = (e: PointerEvent) => {
  if (e.pointerType === 'mouse') {
    isJourneyActive.value = false
  }
}

const pillars = [
  {
    icon: 'auto_awesome',
    title: 'Carismas Vivos',
    desc: 'Dones del Espíritu Santo operando hoy para edificar a la Iglesia.'
  },
  {
    icon: 'temple_hindu',
    title: 'Adoración',
    desc: 'Alabanza vibrante, música y encuentro personal con el Señor.'
  },
  {
    icon: 'groups',
    title: 'Comunidad',
    desc: 'Caminar juntos como hermanos de verdad en fraternidad sincera.'
  },
  {
    icon: 'volunteer_activism',
    title: 'La vida tal como es',
    desc: 'Llevamos la Buena Nueva con nuestra vida, tal y como somos.'
  }
]
</script>

<template>
  <div class="font-jakarta">
    <!-- Deep Forest Teal Signature Section -->
    <section id="esencia" class="relative bg-[#1B4D4F] text-white py-24 sm:py-32 px-6 lg:px-12 overflow-hidden">
      <!-- Kinetic Outline Marquee Accent -->
      <div aria-hidden="true"
        class="select-none pointer-events-none overflow-hidden whitespace-nowrap opacity-20 py-2 -mt-10 mb-10">
        <div class="animate-marquee-slow">
          <span class="font-headline font-black text-6xl sm:text-8xl tracking-tight outline-marquee uppercase pr-10">
            ¿QUIÉNES SOMOS? • PENTECOSTÉS HOY • FE VIVA •
          </span>
          <span class="font-headline font-black text-6xl sm:text-8xl tracking-tight outline-marquee uppercase pr-10">
            ¿QUIÉNES SOMOS? • PENTECOSTÉS HOY • FE VIVA •
          </span>
        </div>
      </div>

      <div class="max-w-7xl mx-auto">
        <div class="grid lg:grid-cols-12 gap-12 lg:gap-16 items-center">
          <!-- Left: Overlapping Photo with Rotating Stamp Badge -->
          <div v-reveal="{ direction: 'left', delay: 80 }" class="lg:col-span-6 relative">
            <div
              class="relative z-10 rounded-3xl overflow-hidden shadow-2xl aspect-[4/3] max-w-xl mx-auto lg:max-w-none border border-white/10 group">
              <img v-parallax="{ range: 18, scale: 1.06 }" alt="Familia y miembros de la comunidad Resucitados RCC"
                class="w-full h-full object-cover object-center"
                src="/img/comunidad-resucitados.jpg" />
              <div
                class="absolute inset-0 bg-gradient-to-t from-[#133738]/90 via-transparent to-transparent pointer-events-none">
              </div>
              <div class="absolute bottom-8 left-8 right-8">
                <h3
                  class="font-headline font-black text-2xl sm:text-3xl text-white tracking-tight uppercase leading-tight">
                  SOMOS GENTE <br />
                  <span class="outline-marquee text-3xl sm:text-4xl">COMO TÚ</span>
                </h3>
              </div>
            </div>

            <!-- Circular Rotating Stamp Badge -->
            <div
              class="absolute -bottom-8 right-2 sm:-right-6 z-20 w-36 h-36 sm:w-44 sm:h-44 flex items-center justify-center pointer-events-none select-none">
              <div class="relative w-full h-full flex items-center justify-center">
                <svg class="w-full h-full animate-[spin_22s_linear_infinite]" viewBox="0 0 160 160">
                  <defs>
                    <path d="M 80, 80 m -60, 0 a 60,60 0 1,1 120,0 a 60,60 0 1,1 -120,0" id="homeStampCirclePath" />
                  </defs>
                  <text fill="#ffffff" class="font-headline" font-size="11.5" font-weight="800" letter-spacing="3.2">
                    <textPath href="#homeStampCirclePath">
                      • VEN Y VIVE • UN NUEVO PENTECOSTÉS
                    </textPath>
                  </text>
                </svg>
                <div
                  class="absolute w-16 h-16 sm:w-20 sm:h-20 rounded-[9999px] bg-[#D49E35] flex items-center justify-center text-[#1B4D4F] shadow-xl">
                  <span class="material-symbols-outlined text-3xl">local_fire_department</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Right: Content & 4 Pillar Cards -->
          <div v-reveal="{ direction: 'right', delay: 140 }" class="lg:col-span-6 space-y-8 mt-6 lg:mt-0">
            <div>
              <span
                class="inline-block px-4 py-1.5 rounded-[9999px] bg-white/10 text-[#D49E35] font-headline text-xs font-extrabold uppercase tracking-widest mb-4">
                Nuestra Esencia
              </span>
              <h2 class="font-headline text-3xl sm:text-5xl font-black tracking-tight leading-tight uppercase">
                Todos tienen un lugar en <span class="text-[#D49E35]">Resucitados</span>.
              </h2>
              <p class="text-white/80 text-base sm:text-lg leading-relaxed mt-5 text-justify">
                Cada semana en Resucitados RCC, católicos, buscadores y personas con sed de Dios nos
                reunimos para alabar con libertad, escuchar la Palabra y experimentar la gracia viva
                del Espíritu Santo que transforma vidas reales.
              </p>
            </div>

            <!-- 4 Clean Pillar Cards -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
              <div v-for="(pillar, idx) in pillars" :key="pillar.title"
                v-reveal="{ direction: 'up', delay: 120 + idx * 70 }"
                class="p-6 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 hover:-translate-y-1 smooth-transition">
                <span class="material-symbols-outlined text-[#D49E35] text-3xl mb-3 block">
                  {{ pillar.icon }}
                </span>
                <h4 class="font-headline font-extrabold text-lg text-white">{{ pillar.title }}</h4>
                <p class="text-white/70 text-xs sm:text-sm mt-1 leading-relaxed text-justify">
                  {{ pillar.desc }}
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Feature Split Highlight Banner -->
    <section class="bg-[#133738] text-white py-20 px-6 lg:px-12 border-t border-white/10">
      <div class="max-w-7xl mx-auto grid lg:grid-cols-12 gap-10 items-center">
        <div v-reveal="{ direction: 'left', delay: 80 }" class="lg:col-span-7 space-y-6">
          <h2 class="font-headline text-3xl sm:text-5xl font-black tracking-tight leading-tight uppercase">
            ¿Buscas una experiencia <br />
            <span class="text-[#D49E35]">que cambie tu vida?</span>
          </h2>
          <div class="space-y-4 max-w-xl text-base sm:text-lg leading-relaxed text-justify">
            <p class="text-white/85">
              Aquí no vienes a ser un espectador. Vienes a
              <strong class="text-white font-semibold">encontrarte con Dios</strong>, sanar el
              corazón, fortalecer tu fe, construir amistades auténticas y descubrir el
              <strong class="text-white font-semibold">propósito que Él tiene para tu vida</strong>.
            </p>

            <p class="text-white/85">
              Somos una familia que ora, celebra, aprende, sirve y anuncia que
              <strong class="text-[#F3D078] font-bold">¡Jesús está vivo y sigue transformando vidas!</strong>
            </p>

            <p class="font-headline text-xs sm:text-sm font-extrabold tracking-[0.16em] text-[#D49E35] uppercase pt-1 text-left">
              Ven a vivir esta experiencia con nosotros.
            </p>

            <!-- Meeting Details with Brand Icons -->
            <ul class="space-y-2.5 pt-1 text-sm sm:text-base text-white/95 font-medium text-left">
              <li class="flex items-center gap-3">
                <span
                  class="w-8 h-8 rounded-xl bg-[#D49E35]/15 border border-[#D49E35]/30 text-[#D49E35] flex items-center justify-center shrink-0"
                >
                  <span class="material-symbols-outlined text-base">calendar_month</span>
                </span>
                <span>Todos los miércoles</span>
              </li>
              <li class="flex items-center gap-3">
                <span
                  class="w-8 h-8 rounded-xl bg-[#D49E35]/15 border border-[#D49E35]/30 text-[#D49E35] flex items-center justify-center shrink-0"
                >
                  <span class="material-symbols-outlined text-base">schedule</span>
                </span>
                <span>7:00 p. m.</span>
              </li>
              <li class="flex items-center gap-3">
                <span
                  class="w-8 h-8 rounded-xl bg-[#D49E35]/15 border border-[#D49E35]/30 text-[#D49E35] flex items-center justify-center shrink-0"
                >
                  <span class="material-symbols-outlined text-base">location_on</span>
                </span>
                <span>Casa Palotinos – Calle 60 #50-16, Prado Centro, Medellín.</span>
              </li>
            </ul>
          </div>
          <div class="pt-2">
            <a href="#events"
              class="inline-flex items-center gap-2 px-7 py-3.5 rounded-[9999px] border-2 border-white/40 text-white font-headline text-xs font-extrabold tracking-widest uppercase hover:bg-[#D49E35] hover:border-[#D49E35] hover:text-[#1B4D4F] smooth-transition active:scale-95">
              QUIERO CONOCER RESUCITADOS
            </a>
          </div>
        </div>

        <div v-reveal="{ direction: 'right', delay: 140 }" class="lg:col-span-5">
          <div
            role="button"
            tabindex="0"
            :aria-pressed="isJourneyActive"
            aria-label="Caminar y confiar en Jesús — Pasa el cursor o toca para iluminar el camino"
            @pointerenter="handleJourneyPointerEnter"
            @pointerleave="handleJourneyPointerLeave"
            @click="toggleJourney"
            @keydown.enter.prevent="toggleJourney"
            @keydown.space.prevent="toggleJourney"
            :class="[
              'relative rounded-3xl overflow-hidden shadow-2xl aspect-[16/10] border-2 cursor-pointer select-none transition-all duration-700 bg-[#0d2729]',
              isJourneyActive
                ? 'border-[#f3d078]/75 shadow-[#d49e35]/30'
                : 'border-white/15'
            ]"
          >
            <!-- Layer 1 (Resting): Real Resucitados Adoration photo (neutralized, natural tone without blue cast) -->
            <img
              alt="Adoración al Santísimo Sacramento en la comunidad Resucitados RCC"
              src="/img/adoracion-santisimo.jpg"
              :class="[
                'w-full h-full object-cover object-center transition-transform duration-[1100ms] ease-out',
                isJourneyActive ? 'scale-[1.03]' : 'scale-100'
              ]"
            />

            <!-- Layer 2 (Active): Transforms into radiant golden Eucharistic light on hover / mobile tap -->
            <img
              alt=""
              aria-hidden="true"
              src="/img/adoracion-santisimo-dorada.jpg"
              :class="[
                'absolute inset-0 w-full h-full object-cover object-center transition-all duration-[1000ms] ease-out',
                isJourneyActive
                  ? 'opacity-100 scale-[1.03] brightness-[1.06] saturate-[1.15]'
                  : 'opacity-0 scale-100'
              ]"
            />

            <!-- Soft Golden Eucharistic Aura Radiating from the Monstrance -->
            <div
              aria-hidden="true"
              :class="[
                'dawn-sweep absolute inset-0 pointer-events-none mix-blend-screen transition-all duration-[1000ms] ease-out',
                isJourneyActive ? 'dawn-sweep--active' : ''
              ]"
            ></div>

            <!-- Subtle Bottom Vignette for Pill Readability -->
            <div
              aria-hidden="true"
              class="absolute inset-x-0 bottom-0 h-20 bg-gradient-to-t from-[#0b2324]/85 via-[#0b2324]/25 to-transparent pointer-events-none"
            ></div>

            <!-- Interactive Caption Pill -->
            <div class="absolute bottom-3.5 left-3.5 right-3.5 z-10 pointer-events-none">
              <div
                :class="[
                  'inline-flex items-center gap-2 px-3.5 py-1.5 rounded-[9999px] backdrop-blur-md border text-[11px] font-headline font-bold tracking-wide transition-all duration-700 shadow-lg max-w-full',
                  isJourneyActive
                    ? 'bg-[#1b4d4f]/85 border-[#f3d078]/60 text-[#f3d078]'
                    : 'bg-[#0d2729]/75 border-white/20 text-white/90'
                ]"
              >
                <span
                  class="material-symbols-outlined text-sm shrink-0"
                  style="font-variation-settings: 'FILL' 1;"
                >
                  {{ isJourneyActive ? 'wb_sunny' : 'touch_app' }}
                </span>
                <span class="truncate">
                  {{
                    isJourneyActive
                      ? '«Yo soy la luz del mundo» — Juan 8, 12'
                      : 'Toca o pasa el cursor — Adora al Señor'
                  }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.dawn-sweep {
  background: radial-gradient(
    circle at 46% 36%,
    rgba(255, 236, 173, 0.52) 0%,
    rgba(212, 158, 53, 0.24) 38%,
    transparent 74%
  );
  opacity: 0;
}

.dawn-sweep--active {
  opacity: 1;
}
</style>
