<script setup lang="ts">
const startYear = 2023
const yearsOfGrace = Math.max(1, new Date().getFullYear() - startYear)

const coreValues = [
  { icon: 'favorite', label: 'Integridad de corazón' },
  { icon: 'diversity_3', label: 'Unidad en la diversidad carismática' },
  { icon: 'volunteer_activism', label: 'Humildad activa' },
  { icon: 'wb_sunny', label: 'Alegría fraterna de la Resurrección' }
]
</script>

<template>
  <section id="historia" class="max-w-7xl mx-auto px-6 lg:px-12 py-16 lg:py-24 font-jakarta">
    <div v-reveal="{ direction: 'up', delay: 60 }"
      class="bg-white rounded-[2.5rem] p-8 sm:p-14 lg:p-16 border border-[#e5e2e1] shadow-sm">
      <!-- Top Row: Historia + Image -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-center">
        <div v-reveal="{ direction: 'left', delay: 100 }" class="lg:col-span-7 space-y-6">
          <span class="inline-block font-headline text-[#006972] text-xs font-black uppercase tracking-[0.2em]">
            Nuestra Trayectoria • Desde 2023
          </span>

          <h2 class="font-headline font-extrabold text-3xl sm:text-5xl text-[#1b4d4f] uppercase tracking-tight">
            Nuestra Historia
          </h2>

          <p class="text-[#1b1c1c]/80 text-base sm:text-lg leading-relaxed text-justify">
            Nuestra comunidad nace, de un Retiro Espiritual de Semana Santa, específicamente del Domingo de Resurrección
            cuando celebrábamos la Victoria de Nuestro Señor Jesucristo sobre la muerte.
            <br>
            <br>
            Algunos jóvenes universitarios y profesionales coincidimos en que no teníamos un espacio de oración para
            continuar cuando acabara el retiro.
            <br>
            <br>
            Tomamos la decisión de reunirnos y orar para que el Señor fuera dando forma a su SUEÑO.
          </p>
        </div>

        <div v-reveal="{ direction: 'right', delay: 140 }" class="lg:col-span-5">
          <div
            class="rounded-3xl overflow-hidden aspect-[4/3] sm:aspect-[5/4] shadow-md border border-neutral-200 group">
            <img v-parallax="{ range: 28, scale: 1.12 }" alt="Oración Comunitaria" class="w-full h-full object-cover"
              src="/img/historia/geminis.jpg" />
          </div>
        </div>
      </div>

      <!-- Second Section: Lo Pequeño Bien Hecho Crece -->
      <div class="mt-16 pt-12 border-t border-[#e5e2e1] grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-center">
        <div v-reveal="{ direction: 'left', delay: 100 }" class="lg:col-span-5 order-2 lg:order-1">
          <div
            class="rounded-3xl overflow-hidden aspect-[4/3] sm:aspect-[5/4] shadow-md border border-neutral-200 group">
            <img v-parallax="{ range: 28, scale: 1.12 }" alt="Comunidad en la Casa Palotti de Medellín"
              class="w-full h-full object-cover" src="/img/historia/casa-palotti.jpg" />
          </div>
        </div>

        <div v-reveal="{ direction: 'right', delay: 140 }" class="lg:col-span-7 space-y-5 order-1 lg:order-2">
          <h3
            class="font-headline font-extrabold text-2xl sm:text-4xl text-[#1b4d4f] uppercase tracking-tight leading-tight">
            Lo Pequeño <span class="text-[#d49e35]">Bien Hecho</span> Crece
          </h3>

          <div class="space-y-4 text-[#1b1c1c]/80 text-base sm:text-lg leading-relaxed text-justify">
            <p>
              Comenzamos esta experiencia de orar ante el Santísimo Sacramento del Altar, cada miércoles en la Casa
              Palotti de Medellín, pues el P. Mariusz Maka, desde el inicio nos abrió las puertas del lugar para
              reunirnos a orar.
            </p>
            <p>
              Comenzamos como 10 personas miércoles a miércoles a compartir la vida y a Soñar para Dios.
            </p>
          </div>
        </div>
      </div>

      <!-- Third Section: Conformamos el Grupo Base & Seminario de Vida en el Espíritu -->
      <div class="mt-16 pt-12 border-t border-[#e5e2e1] space-y-12">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-14 items-center">
          <div v-reveal="{ direction: 'left', delay: 100 }" class="lg:col-span-7 space-y-4">
            <h3
              class="font-headline font-extrabold text-2xl sm:text-4xl text-[#1b4d4f] uppercase tracking-tight leading-tight">
              Conformamos <span class="text-[#d49e35]">El Grupo Base</span>
            </h3>
            <p class="text-[#1b1c1c]/80 text-base sm:text-lg leading-relaxed text-justify">
              Es decir, el grupo que lideraría las actividades, conformaría los servicios y daría inicio a Asambleas de
              Oración.
            </p>
          </div>

          <div v-reveal="{ direction: 'right', delay: 140 }" class="lg:col-span-5">
            <div class="rounded-3xl overflow-hidden aspect-[16/10] shadow-md border border-neutral-200 group">
              <img v-parallax="{ range: 24, scale: 1.1 }" alt="Grupo Base Resucitados"
                class="w-full h-full object-cover" src="/img/historia/grupo-base.jpg" />
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-14 items-center">
          <div v-reveal="{ direction: 'left', delay: 100 }" class="lg:col-span-6 order-2 lg:order-1">
            <div class="rounded-3xl overflow-hidden aspect-[16/10] shadow-md border border-neutral-200 group">
              <img v-parallax="{ range: 24, scale: 1.1 }" alt="Primer Seminario de Vida en el Espíritu"
                class="w-full h-full object-cover" src="/img/historia/seminario-vida.jpg" />
            </div>
          </div>

          <div v-reveal="{ direction: 'right', delay: 140 }" class="lg:col-span-6 space-y-4 order-1 lg:order-2">
            <h3
              class="font-headline font-extrabold text-2xl sm:text-4xl text-[#1b4d4f] uppercase tracking-tight leading-tight">
              <span class="text-[#d49e35]">Luego Dios Soñó</span> con un Seminario de Vida en el Espíritu
            </h3>
            <div class="space-y-3 text-[#1b1c1c]/80 text-base sm:text-lg leading-relaxed text-justify">
              <p>
                Y este fue el gran comienzo de la comunidad como tal, al realizar convocatoria abierta a Jóvenes para
                vivir esta experiencia de iniciación a la Vida Cristiana.
              </p>
              <p>
                Y de 10 personas, pasamos a ser 80.
              </p>
            </div>
          </div>
        </div>
      </div>

      <!-- Stats Row (Editorial Production Design) -->
      <div v-reveal="{ direction: 'up', delay: 80 }" class="mt-14 pt-10 border-t border-[#e5e2e1]">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-5 items-stretch">
          <!-- Unified Flagship "+ Más de" Card (Embracing 3 Años de gracia & 60 Familias unidas) -->
          <div
            class="md:col-span-8 relative rounded-3xl bg-gradient-to-br from-[#1b4d4f] via-[#153e40] to-[#0e2c2e] text-white px-6 py-7 sm:px-9 sm:py-8 shadow-xl shadow-[#1b4d4f]/15 border border-[#2a676a]/50 overflow-hidden flex flex-col sm:flex-row items-center gap-6 sm:gap-8 group smooth-transition hover:-translate-y-1"
          >
            <!-- Ambient Glows & Subtle Decorative "+" Watermark -->
            <div
              aria-hidden="true"
              class="absolute -left-10 -top-10 w-44 h-44 rounded-[9999px] bg-[#d49e35]/20 blur-3xl pointer-events-none"
            ></div>
            <div
              aria-hidden="true"
              class="absolute -right-8 -bottom-12 text-[180px] font-headline font-black text-white/[0.04] leading-none select-none pointer-events-none"
            >
              +
            </div>

            <!-- Sculpted Golden "+" Emblem -->
            <div class="relative z-10 flex flex-col items-center shrink-0">
              <div
                class="w-16 h-16 sm:w-20 sm:h-20 rounded-[9999px] bg-gradient-to-br from-[#f1c766] via-[#d49e35] to-[#b88220] text-[#102e30] shadow-lg shadow-[#d49e35]/30 ring-4 ring-[#d49e35]/20 flex items-center justify-center group-hover:scale-105 smooth-transition"
              >
                <span class="font-headline font-black text-4xl sm:text-5xl leading-none -mt-0.5 select-none">
                  +
                </span>
              </div>
              <span
                class="mt-2 px-3 py-0.5 rounded-[9999px] bg-white/10 border border-white/15 font-headline text-[9px] font-extrabold uppercase tracking-[0.2em] text-[#f3d078]"
              >
                Más de
              </span>
            </div>

            <!-- Two Embraced Metrics with Subtle Vertical Divider -->
            <div
              class="relative z-10 flex-1 w-full grid grid-cols-2 items-center gap-4 sm:gap-0 sm:divide-x sm:divide-white/15"
            >
              <div class="text-center px-2 sm:px-6 space-y-1">
                <span class="font-headline font-black text-4xl sm:text-5xl text-white tracking-tight block leading-none">
                  {{ yearsOfGrace }}
                </span>
                <span
                  class="inline-flex items-center justify-center gap-1 font-headline text-[11px] font-extrabold uppercase tracking-wider text-[#f3d078] pt-1"
                >
                  <span class="material-symbols-outlined text-sm">auto_awesome</span>
                  <span>Años de gracia</span>
                </span>
                <span class="block text-[11px] text-white/60 font-medium">
                  Caminando desde {{ startYear }}
                </span>
              </div>

              <div class="text-center px-2 sm:px-6 space-y-1">
                <span class="font-headline font-black text-4xl sm:text-5xl text-white tracking-tight block leading-none">
                  60
                </span>
                <span
                  class="inline-flex items-center justify-center gap-1 font-headline text-[11px] font-extrabold uppercase tracking-wider text-[#f3d078] pt-1"
                >
                  <span class="material-symbols-outlined text-sm">diversity_3</span>
                  <span>Familias unidas</span>
                </span>
                <span class="block text-[11px] text-white/60 font-medium">
                  En fe y fraternidad
                </span>
              </div>
            </div>
          </div>

          <!-- Companion Flagship Card: 1 Mismo Señor -->
          <div
            class="md:col-span-4 relative rounded-3xl bg-gradient-to-br from-[#fdf8ec] via-[#f6f1e4] to-[#eaf2f1] border-2 border-[#d49e35]/40 px-6 py-7 sm:py-8 text-center flex flex-col items-center justify-center gap-1.5 shadow-md hover:shadow-xl smooth-transition hover:-translate-y-1 overflow-hidden group"
          >
            <div
              aria-hidden="true"
              class="absolute -right-6 -top-6 w-28 h-28 rounded-[9999px] bg-[#d49e35]/15 blur-2xl pointer-events-none"
            ></div>

            <span
              class="relative z-10 w-10 h-10 rounded-2xl bg-[#1b4d4f] text-[#f3d078] flex items-center justify-center shadow-sm mb-1 group-hover:scale-105 smooth-transition"
            >
              <span class="material-symbols-outlined text-xl">church</span>
            </span>
            <span class="relative z-10 font-headline font-black text-4xl sm:text-5xl text-[#1b4d4f] leading-none">
              1
            </span>
            <span class="relative z-10 font-headline text-xs font-extrabold uppercase tracking-widest text-[#b58122] pt-0.5">
              Mismo Señor
            </span>
            <span class="relative z-10 text-[11px] text-[#1b4d4f]/70 italic font-medium">
              Jesucristo Resucitado
            </span>
          </div>
        </div>
      </div>

      <!-- Bottom Row: Misión, Visión y Valores (Editorial Bento Showcase) -->
      <div id="valores" class="mt-16 pt-12 border-t border-[#e5e2e1]">
        <div v-reveal="{ direction: 'up', delay: 60 }" class="text-center max-w-2xl mx-auto mb-10 space-y-2">
          <span
            class="inline-flex items-center gap-2 px-4 py-1 rounded-[9999px] bg-[#eaf2f1] text-[#006972] font-headline text-[11px] font-extrabold uppercase tracking-[0.2em]"
          >
            <span class="w-1.5 h-1.5 rounded-[9999px] bg-[#d49e35]"></span>
            Propósito &amp; Fundamentos
          </span>
          <h3 class="font-headline font-black text-3xl sm:text-4xl text-[#1b4d4f] uppercase tracking-tight">
            Lo Que Nos <span class="text-[#d49e35]">Mueve</span>
          </h3>
        </div>

        <!-- Top 2-Column Bento: Misión (Deep Teal Flagship) & Visión (Horizonte 2030) -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 items-stretch">
          <!-- MISIÓN -->
          <article
            v-reveal="{ direction: 'left', delay: 80 }"
            class="relative rounded-3xl bg-gradient-to-br from-[#1b4d4f] via-[#153e40] to-[#0f2f31] text-white p-7 sm:p-9 lg:p-10 shadow-xl shadow-[#1b4d4f]/15 border border-[#2a676a]/50 overflow-hidden flex flex-col justify-between gap-6 smooth-transition hover:-translate-y-1"
          >
            <!-- Ambient Glow & Giant Watermark -->
            <div
              aria-hidden="true"
              class="absolute -right-12 -top-12 w-48 h-48 rounded-[9999px] bg-[#d49e35]/15 blur-3xl pointer-events-none"
            ></div>
            <span
              aria-hidden="true"
              class="absolute top-3 right-6 font-headline font-black text-7xl sm:text-8xl text-white/[0.06] select-none pointer-events-none leading-none"
            >
              01
            </span>

            <div class="relative z-10 space-y-6">
              <div class="flex items-center gap-4">
                <div
                  class="w-13 h-13 rounded-2xl bg-gradient-to-br from-[#f1c766] to-[#c78f24] text-[#102e30] flex items-center justify-center shadow-lg shadow-[#d49e35]/25 shrink-0 p-3"
                >
                  <span class="material-symbols-outlined text-2xl">explore</span>
                </div>
                <div>
                  <span class="font-headline text-[10px] font-extrabold uppercase tracking-[0.22em] text-[#f3d078] block">
                    Nuestra Razón de Ser
                  </span>
                  <h4 class="font-headline font-black text-2xl sm:text-3xl text-white uppercase tracking-tight leading-none mt-1">
                    Misión
                  </h4>
                </div>
              </div>

              <div class="space-y-4 text-sm sm:text-[15px] leading-relaxed text-justify">
                <p class="text-white/90">
                  Somos <strong class="text-white font-bold">Resucitados</strong>, una comunidad de
                  fe que vive bajo la
                  <strong class="text-[#f3d078] font-bold">fuerza transformadora del Espíritu Santo</strong>,
                  cimentada en la espiritualidad de la Renovación Católica Carismática; comprometidos
                  a caminar juntos como hermanos, cultivando una
                  <strong class="text-white font-semibold">experiencia viva del amor de Dios</strong>
                  que toca todas las dimensiones del ser humano.
                </p>

                <p
                  class="text-white/90 border-l-[3px] border-[#d49e35] pl-4 py-2 bg-white/[0.06] rounded-r-xl pr-4"
                >
                  A través del acompañamiento fraterno, alegría auténtica y esperanza que abraza,
                  buscamos renovar corazones, restaurar vidas y ser testigos del
                  <strong class="text-[#f3d078] font-bold">poder de Cristo Resucitado</strong> en el
                  mundo de hoy.
                </p>
              </div>
            </div>
          </article>

          <!-- VISIÓN -->
          <article
            v-reveal="{ direction: 'right', delay: 120 }"
            class="relative rounded-3xl bg-white p-7 sm:p-9 lg:p-10 shadow-lg shadow-[#1b4d4f]/5 border-2 border-[#1b4d4f]/15 overflow-hidden flex flex-col justify-between gap-6 smooth-transition hover:-translate-y-1 hover:border-[#007681]/35"
          >
            <!-- Giant Watermark 2030 -->
            <span
              aria-hidden="true"
              class="absolute top-3 right-5 font-headline font-black text-6xl sm:text-7xl text-[#1b4d4f]/[0.05] select-none pointer-events-none leading-none"
            >
              2030
            </span>

            <div class="relative z-10 space-y-6">
              <div class="flex items-center justify-between gap-3">
                <div class="flex items-center gap-4">
                  <div
                    class="w-13 h-13 rounded-2xl bg-[#007681] text-white flex items-center justify-center shadow-md shadow-[#007681]/25 shrink-0 p-3"
                  >
                    <span class="material-symbols-outlined text-2xl">visibility</span>
                  </div>
                  <div>
                    <span class="font-headline text-[10px] font-extrabold uppercase tracking-[0.22em] text-[#007681] block">
                      Horizonte Comunitario
                    </span>
                    <h4 class="font-headline font-black text-2xl sm:text-3xl text-[#1b4d4f] uppercase tracking-tight leading-none mt-1">
                      Visión
                    </h4>
                  </div>
                </div>
                <span
                  class="px-3.5 py-1 rounded-[9999px] bg-[#d49e35]/15 border border-[#d49e35]/40 text-[#9a6e17] font-headline text-xs font-black tracking-wider shrink-0"
                >
                  2030
                </span>
              </div>

              <div class="space-y-4 text-sm sm:text-[15px] leading-relaxed text-justify">
                <p class="text-[#1b1c1c]/80">
                  <strong class="text-[#1b4d4f] font-extrabold">Para el 2030</strong>, Resucitados
                  será una comunidad sólida y vibrante dentro de la Renovación Católica Carismática,
                  reconocida por su capacidad de
                  <strong class="text-[#007681] font-bold">acoger y abrazar todas las realidades humanas</strong>.
                  Seremos un espacio de fraternidad genuina, formación integral y servicio
                  comprometido, donde el amor de Dios se manifieste como fuerza viva que transforma
                  vidas.
                </p>

                <p
                  class="text-[#1b4d4f] bg-[#eaf2f1]/80 border-l-4 border-[#007681] rounded-r-2xl p-4 font-medium"
                >
                  Nuestra presencia se extenderá con impacto profundo y auténtico por todo el
                  <strong class="font-extrabold">Área Metropolitana del Valle de Aburrá</strong>,
                  llevando esperanza, unidad y renovación a cada rincón, y siendo luz en medio de
                  los desafíos de nuestro tiempo.
                </p>
              </div>
            </div>
          </article>
        </div>

        <!-- Bottom Full-Width Bento Card: VALORES -->
        <article
          v-reveal="{ direction: 'up', delay: 140 }"
          class="mt-6 relative rounded-3xl bg-gradient-to-r from-[#fdf8ec] via-[#f7f2e4] to-[#eaf2f1] border-2 border-[#d49e35]/35 p-7 sm:p-9 shadow-md overflow-hidden"
        >
          <div
            aria-hidden="true"
            class="absolute -right-10 -bottom-10 w-44 h-44 rounded-[9999px] bg-[#d49e35]/15 blur-3xl pointer-events-none"
          ></div>

          <div class="relative z-10 space-y-6">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
              <div class="flex items-center gap-4">
                <div
                  class="w-12 h-12 rounded-2xl bg-[#d49e35] text-[#102e30] flex items-center justify-center shadow-md shrink-0"
                >
                  <span class="material-symbols-outlined text-2xl">favorite</span>
                </div>
                <div>
                  <span class="font-headline text-[10px] font-extrabold uppercase tracking-[0.22em] text-[#b58122] block">
                    Pilares de Vida
                  </span>
                  <h4 class="font-headline font-black text-2xl text-[#1b4d4f] uppercase tracking-tight leading-none mt-1">
                    Valores
                  </h4>
                </div>
              </div>

              <p class="text-sm text-[#1b4d4f]/80 max-w-xl leading-relaxed md:text-right font-medium">
                Integridad de corazón, Unidad en la diversidad carismática, Humildad activa y
                alegría fraterna que brota de la Resurrección.
              </p>
            </div>

            <!-- 4 Interactive Value Pillars -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5">
              <div
                v-for="val in coreValues"
                :key="val.label"
                class="bg-white/90 backdrop-blur-sm rounded-2xl px-4 py-3.5 border border-[#1b4d4f]/10 shadow-xs flex items-center gap-3 smooth-transition hover:-translate-y-0.5 hover:border-[#d49e35]/60 hover:shadow-md"
              >
                <span
                  class="w-9 h-9 rounded-xl bg-[#eaf2f1] text-[#1b4d4f] flex items-center justify-center shrink-0"
                >
                  <span class="material-symbols-outlined text-lg text-[#007681]">{{ val.icon }}</span>
                </span>
                <span class="font-headline text-xs font-extrabold text-[#1b4d4f] leading-snug">
                  {{ val.label }}
                </span>
              </div>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>
