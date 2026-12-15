<script setup lang="ts">
const familyValues = [
  {
    icon: 'diversity_3',
    title: 'Un solo Cuerpo',
    text: 'Cada don suma y ningún servicio es pequeño cuando nace del amor.'
  },
  {
    icon: 'favorite',
    title: 'Rostros Reales',
    text: 'Familias, jóvenes y hermanos reales caminando y sirviendo juntos.'
  },
  {
    icon: 'auto_awesome',
    title: 'Tu lugar te espera',
    text: 'Siempre hay espacio para poner al servicio lo que Dios sembró en ti.'
  }
]
</script>

<template>
  <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pb-20 pt-4 font-jakarta">
    <div
      v-reveal="{ direction: 'up', delay: 40 }"
      class="bg-[#eaf2f1] rounded-[2.5rem] p-6 sm:p-10 lg:p-14 border border-[#1b4d4f]/15 shadow-sm overflow-hidden"
    >
      <!-- Centered Editorial Header -->
      <div class="text-center max-w-3xl mx-auto mb-8 sm:mb-10">
        <span
          class="inline-flex items-center gap-2 px-4 py-1.5 rounded-[9999px] bg-[#1b4d4f]/10 border border-[#1b4d4f]/15 text-[#007681] font-headline text-[11px] font-extrabold uppercase tracking-[0.18em] mb-4"
        >
          <span class="material-symbols-outlined text-sm text-[#d49e35]">groups</span>
          Un solo Cuerpo · Muchos Dones
        </span>
        <h2
          class="font-headline text-3xl sm:text-4xl lg:text-5xl font-extrabold text-[#1b4d4f] tracking-tight uppercase leading-[1.08]"
        >
          Todos somos parte de <span class="text-[#d49e35]">esta Misión</span>
        </h2>
        <p class="mt-4 text-[#404848] text-sm sm:text-base lg:text-lg leading-relaxed">
          Detrás de cada ministerio no hay cargos ni estructuras frías: somos una familia viva,
          hermanos con dones distintos unidos por un mismo Espíritu para servir a Dios y a la
          comunidad.
        </p>
      </div>

      <!-- Wide Full-Bleed Group Photo Frame (16:9 so every single person is clearly visible) -->
      <div
        v-reveal="{ direction: 'scale', delay: 100 }"
        class="relative rounded-3xl overflow-hidden shadow-2xl shadow-[#1b4d4f]/15 border-2 border-white bg-[#133738] aspect-[16/9]"
      >
        <img
          src="/img/familia-ministerios.jpg"
          alt="Todos los miembros y servidores de los ministerios de Resucitados RCC reunidos en comunidad"
          class="w-full h-full object-cover object-center"
        />

        <!-- Gentle bottom gradient only at the very edge for the scripture pill -->
        <div
          aria-hidden="true"
          class="pointer-events-none absolute inset-x-0 bottom-0 h-24 bg-gradient-to-t from-[#0e2d2f]/80 via-[#0e2d2f]/25 to-transparent"
        ></div>

        <div class="absolute bottom-3.5 left-4 right-4 sm:bottom-5 sm:left-6 sm:right-6 flex flex-wrap items-center justify-between gap-2">
          <span
            class="inline-flex items-center gap-2 px-4 py-1.5 rounded-[9999px] bg-[#0e2d2f]/80 backdrop-blur-md border border-[#e4b856]/40 text-[#f5d588] text-[11px] sm:text-xs font-headline font-bold tracking-wide shadow-lg"
          >
            <span class="material-symbols-outlined text-sm text-[#e4b856]">auto_awesome</span>
            «Hay diversidad de dones, pero un mismo Espíritu» — 1 Cor 12, 4
          </span>

          <span
            class="hidden sm:inline-flex items-center px-3.5 py-1.5 rounded-[9999px] bg-white/15 backdrop-blur-md border border-white/25 text-white text-[11px] font-headline font-bold uppercase tracking-widest"
          >
            Familia Resucitados RCC
          </span>
        </div>
      </div>

      <!-- 3 Supporting Community Pillars -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mt-7">
        <div
          v-for="(item, idx) in familyValues"
          :key="item.title"
          v-reveal="{ direction: 'up', delay: 140 + idx * 70 }"
          class="flex items-start gap-3.5 p-4 sm:p-5 rounded-2xl bg-white/85 border border-[#1b4d4f]/10 hover:bg-white hover:shadow-md smooth-transition"
        >
          <div
            class="w-10 h-10 rounded-xl bg-[#1b4d4f] text-[#f3d078] flex items-center justify-center shrink-0 shadow-sm"
          >
            <span class="material-symbols-outlined text-xl">{{ item.icon }}</span>
          </div>
          <div>
            <h3 class="font-headline font-extrabold text-[#1b4d4f] text-sm sm:text-base leading-snug">
              {{ item.title }}
            </h3>
            <p class="text-[#404848] text-xs sm:text-sm leading-relaxed mt-1">
              {{ item.text }}
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
