<script setup>
import Cabecera from './components/Cabecera.vue'
import CuentaAtras from './components/CuentaAtras.vue'
import Cartel from './components/Cartel.vue'
import Programacion from './components/Programacion.vue'
import Entradas from './components/Entradas.vue'
import PieDePagina from './components/PieDePagina.vue'

// Datos de ejemplo del festival (fáciles de cambiar)
const festival = {
  nombre: 'Aurora Fest',
  lema: 'Tres días. Un solo latido.',
  lugar: 'Parque de la Marina, Alicante',
  inicio: '2027-07-16T18:00:00',
  textoFechas: '16 · 17 · 18 de julio de 2027',
}
</script>

<template>
  <Cabecera :festival="festival" />
  <main>
    <CuentaAtras :fecha="festival.inicio" />
    <Cartel />
    <Programacion />
    <Entradas />
  </main>
  <PieDePagina :nombre="festival.nombre" />
</template>
