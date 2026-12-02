<script setup lang="ts">
const startYear = 2023
const yearsOfGrace = Math.max(1, new Date().getFullYear() - startYear)

const stats = [
  { value: `${yearsOfGrace}+`, label: 'Años de gracia', spanFullOnMobile: false },
  { value: '60+', label: 'Familias unidas', spanFullOnMobile: false },
  { value: '1', label: 'Mismo Señor', spanFullOnMobile: true }
]

const foundations = [
  {
    icon: 'explore',
    iconBg: 'bg-[#1b4d4f] text-white',
    title: 'Misión',
    paragraphs: [
      'Somos Resucitados, una comunidad de fe que vive bajo la fuerza transformadora del Espíritu Santo, cimentada en la espiritualidad de la Renovación Católica Carismática; comprometidos a caminar juntos como hermanos, cultivando una experiencia viva del amor de Dios que toca todas las dimensiones del ser humano.',
      'A través del acompañamiento fraterno, alegría auténtica y esperanza que abraza, buscamos renovar corazones, restaurar vidas y ser testigos del poder de Cristo Resucitado en el mundo de hoy.'
    ]
  },
  {
    icon: 'visibility',
    iconBg: 'bg-[#007681] text-white',
    title: 'Visión',
    paragraphs: [
      'Para el 2030, Resucitados será una comunidad sólida y vibrante dentro de la Renovación Católica Carismática, reconocida por su capacidad de acoger y abrazar todas las realidades humanas. Seremos un espacio de fraternidad genuina, formación integral y servicio comprometido, donde el amor de Dios se manifieste como fuerza viva que transforma vidas.',
      'Nuestra presencia se extenderá con impacto profundo y auténtico por todo el Área Metropolitana del Valle de Aburrá, llevando esperanza, unidad y renovación a cada rincón, y siendo luz en medio de los desafíos de nuestro tiempo.'
    ]
  },
  {
    icon: 'favorite',
    iconBg: 'bg-[#d49e35] text-[#1b1c1c]',
    title: 'Valores',
    paragraphs: [
      'Integridad de corazón, Unidad en la diversidad carismática, Humildad activa y alegría fraterna que brota de la Resurrección.'
    ]
  }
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

      <!-- Stats Row -->
      <div v-reveal="{ direction: 'up', delay: 80 }" class="mt-14 pt-10 border-t border-[#e5e2e1]">
        <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 sm:gap-6">
          <div v-for="stat in stats" :key="stat.label" :class="[
            'bg-[#eaf2f1] rounded-2xl p-5 text-center smooth-transition hover:-translate-y-0.5',
            stat.spanFullOnMobile ? 'col-span-2 sm:col-span-1' : ''
          ]">
            <span class="font-headline font-black text-3xl sm:text-4xl text-[#1b4d4f] block">
              {{ stat.value }}
            </span>
            <span class="font-headline text-[11px] font-bold uppercase tracking-wider text-[#006972]">
              {{ stat.label }}
            </span>
          </div>
        </div>
      </div>

      <!-- Bottom Row: Misión, Visión y Valores -->
      <div id="valores" class="mt-16 pt-12 border-t border-[#e5e2e1]">
        <div v-reveal="{ direction: 'up', delay: 60 }" class="text-center max-w-xl mx-auto mb-10">
          <span class="font-headline text-xs font-bold uppercase tracking-widest text-[#006972]">
            Propósito &amp; Fundamentos
          </span>
          <h3 class="font-headline font-extrabold text-2xl sm:text-3xl text-[#1b4d4f] uppercase tracking-tight mt-1">
            Lo Que Nos Mueve
          </h3>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div v-for="(item, idx) in foundations" :key="item.title" v-reveal="{ direction: 'up', delay: 80 + idx * 80 }"
            class="bg-[#eaf2f1] rounded-3xl p-8 border border-[#c0c8c8]/40 hover:-translate-y-1.5 hover:shadow-md smooth-transition">
            <div :class="[
              'w-12 h-12 rounded-2xl flex items-center justify-center mb-6 shadow-sm',
              item.iconBg
            ]">
              <span class="material-symbols-outlined text-2xl">{{ item.icon }}</span>
            </div>
            <h4 class="font-headline font-black text-xl text-[#1b4d4f] uppercase tracking-tight mb-3">
              {{ item.title }}
            </h4>
            <div class="space-y-3">
              <p v-for="(paragraph, pIdx) in item.paragraphs" :key="pIdx"
                class="text-[#1b1c1c]/75 text-sm leading-relaxed text-justify">
                {{ paragraph }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
