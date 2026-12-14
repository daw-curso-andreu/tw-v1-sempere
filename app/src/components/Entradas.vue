<script setup>
// Entradas de ejemplo (fáciles de cambiar). `recomendada` destaca la tarjeta.
const entradas = [
  {
    id: 1,
    nombre: 'General',
    precio: 59,
    descripcion: 'Acceso a los tres días',
    ventajas: ['Acceso a todos los escenarios', 'Zona de comida y bebida', 'Camping no incluido'],
    recomendada: false,
  },
  {
    id: 2,
    nombre: 'VIP',
    precio: 149,
    descripcion: 'La mejor experiencia',
    ventajas: ['Todo lo de General', 'Zona VIP frente al escenario', 'Barra libre de agua y refrescos', 'Acceso rápido sin colas'],
    recomendada: true,
  },
  {
    id: 3,
    nombre: 'Abono Joven',
    precio: 45,
    descripcion: 'Para menores de 26 años',
    ventajas: ['Acceso a los tres días', 'Acceso a todos los escenarios', 'Presentar DNI en la entrada'],
    recomendada: false,
  },
]
</script>

<template>
  <section id="entradas" class="bg-indigo-950 px-6 py-20 text-white">
    <div class="mx-auto max-w-6xl">
      <h2 class="text-center text-3xl font-black uppercase tracking-tight sm:text-5xl">Entradas</h2>
      <p class="mx-auto mt-3 max-w-xl text-center text-slate-300">
        Elige tu abono antes de que se agote.
      </p>

      <div class="mt-14 grid grid-cols-1 items-center gap-6 md:grid-cols-3">
        <article
          v-for="entrada in entradas"
          :key="entrada.id"
          :class="
            entrada.recomendada
              ? 'bg-gradient-to-br from-fuchsia-600 to-purple-700 ring-4 ring-amber-300 md:scale-105 md:py-12'
              : 'bg-white/5 ring-1 ring-white/10'
          "
          class="relative flex flex-col rounded-2xl p-8 transition duration-300 hover:-translate-y-1"
        >
          <span
            v-if="entrada.recomendada"
            class="absolute -top-4 left-1/2 -translate-x-1/2 animate-pulse rounded-full bg-amber-300 px-4 py-1 text-xs font-bold uppercase tracking-wider text-indigo-950"
          >
            Recomendada
          </span>

          <h3 class="text-2xl font-extrabold">{{ entrada.nombre }}</h3>
          <p class="text-sm text-fuchsia-100">{{ entrada.descripcion }}</p>
          <p class="mt-6 text-5xl font-black">{{ entrada.precio }} <span class="text-2xl">€</span></p>

          <ul class="mt-6 flex-1 space-y-2 text-sm">
            <li v-for="ventaja in entrada.ventajas" :key="ventaja" class="flex gap-2">
              <span aria-hidden="true" class="text-amber-300">✓</span>
              {{ ventaja }}
            </li>
          </ul>

          <a
            href="#entradas"
            :class="
              entrada.recomendada
                ? 'bg-amber-300 text-indigo-950 hover:bg-amber-200'
                : 'bg-white/10 hover:bg-white/20'
            "
            class="mt-8 rounded-full px-6 py-3 text-center font-bold transition focus:outline-none focus-visible:ring-4 focus-visible:ring-white/70"
          >
            Comprar {{ entrada.nombre }}
          </a>
        </article>
      </div>
    </div>
  </section>
</template>
