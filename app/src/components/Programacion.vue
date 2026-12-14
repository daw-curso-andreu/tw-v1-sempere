<script setup>
// Programación de ejemplo (fácil de cambiar)
const dias = [
  {
    id: 1,
    nombre: 'Viernes 16',
    tema: 'Noche de apertura',
    actuaciones: [
      { hora: '18:00', artista: 'Orquesta Pixel', escenario: 'Escenario Alba' },
      { hora: '20:00', artista: 'Marea Baja', escenario: 'Escenario Alba' },
      { hora: '22:30', artista: 'Luna Salvaje', escenario: 'Escenario Principal' },
      { hora: '00:30', artista: 'DJ Neón', escenario: 'Carpa Eléctrica' },
    ],
  },
  {
    id: 2,
    nombre: 'Sábado 17',
    tema: 'Día de guitarras',
    actuaciones: [
      { hora: '17:00', artista: 'Verano Eterno', escenario: 'Escenario Alba' },
      { hora: '19:30', artista: 'Sol y Sombra', escenario: 'Escenario Alba' },
      { hora: '22:00', artista: 'Los Cuervos', escenario: 'Escenario Principal' },
      { hora: '01:00', artista: 'DJ Neón', escenario: 'Carpa Eléctrica' },
    ],
  },
  {
    id: 3,
    nombre: 'Domingo 18',
    tema: 'Gran final',
    actuaciones: [
      { hora: '17:00', artista: 'Kira', escenario: 'Escenario Alba' },
      { hora: '19:00', artista: 'Orquesta Pixel', escenario: 'Carpa Eléctrica' },
      { hora: '21:00', artista: 'Los Cuervos', escenario: 'Escenario Principal' },
      { hora: '23:00', artista: 'Luna Salvaje', escenario: 'Escenario Principal' },
    ],
  },
]
</script>

<template>
  <section id="programacion" class="bg-gradient-to-b from-slate-950 to-indigo-950 px-6 py-20 text-white">
    <div class="mx-auto max-w-6xl">
      <h2 class="text-center text-3xl font-black uppercase tracking-tight sm:text-5xl">
        Programación
      </h2>
      <p class="mx-auto mt-3 max-w-xl text-center text-slate-400">
        Tres días de música sin parar. Consulta los horarios y no te pierdas nada.
      </p>

      <div class="mt-12 grid grid-cols-1 gap-6 md:grid-cols-3">
        <article
          v-for="dia in dias"
          :key="dia.id"
          class="rounded-2xl bg-white/5 p-6 ring-1 ring-white/10 transition duration-300 hover:bg-white/10"
        >
          <h3 class="text-2xl font-extrabold text-amber-300">{{ dia.nombre }}</h3>
          <p class="mb-5 text-sm text-fuchsia-200">{{ dia.tema }}</p>

          <ol class="space-y-4">
            <li
              v-for="act in dia.actuaciones"
              :key="act.hora + act.artista"
              class="flex gap-4 border-t border-white/10 pt-4"
            >
              <time class="w-14 shrink-0 font-mono text-lg font-bold text-amber-200">
                {{ act.hora }}
              </time>
              <div>
                <p class="font-semibold">{{ act.artista }}</p>
                <p class="text-sm text-slate-400">{{ act.escenario }}</p>
              </div>
            </li>
          </ol>
        </article>
      </div>
    </div>
  </section>
</template>
