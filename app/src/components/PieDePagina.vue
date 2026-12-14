<script setup>
defineProps({
  nombre: { type: String, default: 'Aurora Fest' },
})

// Redes de ejemplo (cambiar los enlaces por los reales)
const redes = [
  {
    nombre: 'Instagram',
    href: 'https://instagram.com',
    icono: 'M7.8 2h8.4A5.8 5.8 0 0 1 22 7.8v8.4a5.8 5.8 0 0 1-5.8 5.8H7.8A5.8 5.8 0 0 1 2 16.2V7.8A5.8 5.8 0 0 1 7.8 2Zm-.2 2A3.6 3.6 0 0 0 4 7.6v8.8A3.6 3.6 0 0 0 7.6 20h8.8a3.6 3.6 0 0 0 3.6-3.6V7.6A3.6 3.6 0 0 0 16.4 4H7.6Zm9.65 1.5a1.25 1.25 0 1 1 0 2.5 1.25 1.25 0 0 1 0-2.5ZM12 7a5 5 0 1 1 0 10 5 5 0 0 1 0-10Zm0 2a3 3 0 1 0 0 6 3 3 0 0 0 0-6Z',
  },
  {
    nombre: 'X',
    href: 'https://x.com',
    icono: 'M18.2 2.25h3.3l-7.2 8.26 8.5 11.24h-6.66l-5.2-6.82-5.97 6.82H1.66l7.7-8.84L1.25 2.25h6.83l4.7 6.23 5.42-6.23Zm-1.16 17.52h1.83L7.08 4.13H5.12l11.92 15.64Z',
  },
  {
    nombre: 'YouTube',
    href: 'https://youtube.com',
    icono: 'M21.6 7.2a2.5 2.5 0 0 0-1.76-1.77C18.27 5 12 5 12 5s-6.27 0-7.84.43A2.5 2.5 0 0 0 2.4 7.2C2 8.78 2 12 2 12s0 3.22.4 4.8a2.5 2.5 0 0 0 1.76 1.77C5.73 19 12 19 12 19s6.27 0 7.84-.43a2.5 2.5 0 0 0 1.76-1.77C22 15.22 22 12 22 12s0-3.22-.4-4.8ZM10 15V9l5.2 3L10 15Z',
  },
  {
    nombre: 'TikTok',
    href: 'https://tiktok.com',
    icono: 'M16.6 2h-3.2v13.3a2.9 2.9 0 1 1-2.9-2.9c.3 0 .6 0 .8.1V9.2a6.1 6.1 0 1 0 5.3 6.1V8.6A7.5 7.5 0 0 0 21 10V6.8A4.3 4.3 0 0 1 16.6 2Z',
  },
]

const anio = new Date().getFullYear()
</script>

<template>
  <footer id="contacto" class="bg-gradient-to-t from-black to-indigo-950 px-6 py-14 text-center text-white">
    <p class="text-2xl font-black uppercase tracking-wide">{{ nombre }}</p>
    <p class="mt-2 text-sm text-slate-400">Síguenos y no te pierdas ninguna novedad</p>

    <ul class="mt-8 flex justify-center gap-4">
      <li v-for="red in redes" :key="red.nombre">
        <a
          :href="red.href"
          target="_blank"
          rel="noopener noreferrer"
          :aria-label="red.nombre"
          class="flex size-12 items-center justify-center rounded-full bg-white/10 transition duration-300 hover:-translate-y-1 hover:bg-amber-300 hover:text-indigo-950 focus:outline-none focus-visible:ring-4 focus-visible:ring-white/70"
        >
          <svg viewBox="0 0 24 24" fill="currentColor" class="size-6" aria-hidden="true">
            <path :d="red.icono" />
          </svg>
        </a>
      </li>
    </ul>

    <p class="mt-10 text-xs text-slate-500">© {{ anio }} {{ nombre }}. Proyecto de ejemplo para clase.</p>
  </footer>
</template>
