<script setup>
// Artistas de ejemplo (fáciles de cambiar). Los degradados hacen de "foto".
const artistas = [
  { id: 1, nombre: 'Luna Salvaje', estilo: 'Pop alternativo', emoji: '🌙', degradado: 'from-fuchsia-500 to-purple-700', cabeza: true },
  { id: 2, nombre: 'Los Cuervos', estilo: 'Rock', emoji: '🎸', degradado: 'from-red-500 to-orange-600', cabeza: true },
  { id: 3, nombre: 'DJ Neón', estilo: 'Electrónica', emoji: '🎧', degradado: 'from-cyan-400 to-blue-600', cabeza: false },
  { id: 4, nombre: 'Marea Baja', estilo: 'Indie', emoji: '🌊', degradado: 'from-teal-400 to-emerald-600', cabeza: false },
  { id: 5, nombre: 'Sol y Sombra', estilo: 'Flamenco fusión', emoji: '☀️', degradado: 'from-amber-400 to-rose-500', cabeza: false },
  { id: 6, nombre: 'Kira', estilo: 'Hip hop', emoji: '🎤', degradado: 'from-violet-500 to-indigo-700', cabeza: false },
  { id: 7, nombre: 'Orquesta Pixel', estilo: 'Chiptune', emoji: '👾', degradado: 'from-lime-400 to-green-600', cabeza: false },
  { id: 8, nombre: 'Verano Eterno', estilo: 'Reggae', emoji: '🌴', degradado: 'from-yellow-400 to-orange-500', cabeza: false },
]
</script>

<template>
  <section id="cartel" class="bg-slate-950 px-6 py-20 text-white">
    <div class="mx-auto max-w-6xl">
      <h2 class="text-center text-3xl font-black uppercase tracking-tight sm:text-5xl">Cartel</h2>
      <p class="mx-auto mt-3 max-w-xl text-center text-slate-400">
        Ocho artistas, tres escenarios y ni un minuto de silencio.
      </p>

      <ul class="mt-12 grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-4">
        <li
          v-for="artista in artistas"
          :key="artista.id"
          :class="artista.cabeza ? 'lg:col-span-2' : ''"
          class="group"
        >
          <article
            :class="artista.degradado"
            class="flex h-full min-h-48 flex-col justify-end rounded-2xl bg-gradient-to-br p-6 shadow-lg transition duration-300 hover:-translate-y-1 hover:shadow-2xl"
          >
            <span class="text-5xl" aria-hidden="true">{{ artista.emoji }}</span>
            <h3
              :class="artista.cabeza ? 'text-3xl' : 'text-xl'"
              class="mt-4 font-extrabold"
            >
              {{ artista.nombre }}
            </h3>
            <p class="text-sm text-white/80">
              {{ artista.estilo }}<span v-if="artista.cabeza"> · Cabeza de cartel</span>
            </p>
          </article>
        </li>
      </ul>
    </div>
  </section>
</template>
