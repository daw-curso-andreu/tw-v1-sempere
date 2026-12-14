<script setup>
defineProps({
  festival: { type: Object, required: true },
})

const enlaces = [
  { texto: 'Cartel', href: '#cartel' },
  { texto: 'Programación', href: '#programacion' },
  { texto: 'Entradas', href: '#entradas' },
]
</script>

<template>
  <header
    id="inicio"
    class="relative flex min-h-screen flex-col overflow-hidden bg-gradient-to-br from-fuchsia-600 via-purple-800 to-indigo-950 text-white"
  >
    <nav class="flex items-center justify-between px-4 py-5 sm:px-6 md:px-12" aria-label="Principal">
      <a
        href="#inicio"
        class="whitespace-nowrap text-lg font-extrabold tracking-wide sm:text-xl hover:text-amber-300 focus:outline-none focus-visible:ring-2 focus-visible:ring-amber-300"
      >
        {{ festival.nombre }}
      </a>
      <ul class="flex gap-3 text-xs font-medium sm:gap-8 sm:text-sm">
        <li v-for="enlace in enlaces" :key="enlace.href">
          <a
            :href="enlace.href"
            class="rounded px-1 hover:text-amber-300 focus:outline-none focus-visible:ring-2 focus-visible:ring-amber-300"
          >
            {{ enlace.texto }}
          </a>
        </li>
      </ul>
    </nav>

    <div class="flex flex-1 flex-col items-center justify-center px-6 pb-16 text-center">
      <p class="mb-4 text-sm font-semibold uppercase tracking-[0.3em] text-amber-300 sm:text-base">
        {{ festival.textoFechas }}
      </p>
      <h1 class="text-5xl font-black uppercase leading-none tracking-tight sm:text-7xl lg:text-9xl">
        {{ festival.nombre }}
      </h1>
      <p class="mt-6 max-w-xl text-lg text-fuchsia-100 sm:text-xl">{{ festival.lema }}</p>
      <p class="mt-2 text-sm text-fuchsia-200">📍 {{ festival.lugar }}</p>
      <a
        href="#entradas"
        class="mt-10 rounded-full bg-amber-400 px-8 py-3 font-bold text-indigo-950 transition hover:bg-amber-300 focus:outline-none focus-visible:ring-4 focus-visible:ring-white/70"
      >
        Consigue tu entrada
      </a>
      <a
        href="#cuenta-atras"
        aria-label="Bajar a la cuenta atrás"
        class="mt-12 animate-bounce text-3xl hover:text-amber-300 focus:outline-none focus-visible:ring-2 focus-visible:ring-amber-300"
      >
        ↓
      </a>
    </div>
  </header>
</template>
