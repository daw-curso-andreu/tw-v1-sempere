<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  fecha: { type: String, required: true },
})

const destino = new Date(props.fecha).getTime()
const restante = ref({ dias: 0, horas: 0, minutos: 0, segundos: 0 })
const terminada = ref(false)
let temporizador = null

function actualizar() {
  const diff = destino - Date.now()
  if (diff <= 0) {
    restante.value = { dias: 0, horas: 0, minutos: 0, segundos: 0 }
    terminada.value = true
    clearInterval(temporizador)
    return
  }
  restante.value = {
    dias: Math.floor(diff / 86400000),
    horas: Math.floor((diff / 3600000) % 24),
    minutos: Math.floor((diff / 60000) % 60),
    segundos: Math.floor((diff / 1000) % 60),
  }
}

onMounted(() => {
  actualizar()
  temporizador = setInterval(actualizar, 1000)
})

onUnmounted(() => clearInterval(temporizador))

const etiquetas = { dias: 'Días', horas: 'Horas', minutos: 'Minutos', segundos: 'Segundos' }
const dos = (n) => String(n).padStart(2, '0')
</script>

<template>
  <section id="cuenta-atras" class="bg-indigo-950 px-6 py-14 text-center text-white">
    <h2 class="mb-8 text-sm font-semibold uppercase tracking-[0.3em] text-amber-300 sm:text-base">
      {{ terminada ? '¡Ya está aquí!' : 'Empieza en' }}
    </h2>
    <div
      class="mx-auto grid max-w-3xl grid-cols-2 gap-4 sm:grid-cols-4 sm:gap-6"
      role="timer"
      aria-live="off"
    >
      <div
        v-for="(valor, clave) in restante"
        :key="clave"
        class="rounded-2xl bg-white/10 px-4 py-6 ring-1 ring-white/20 backdrop-blur"
      >
        <span class="block text-5xl font-black tabular-nums sm:text-6xl">{{ dos(valor) }}</span>
        <span class="mt-2 block text-xs uppercase tracking-widest text-fuchsia-200">
          {{ etiquetas[clave] }}
        </span>
      </div>
    </div>
  </section>
</template>
