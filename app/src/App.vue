<script setup>
import Cabecera from './components/Cabecera.vue'
import CuentaAtras from './components/CuentaAtras.vue'
import Cartel from './components/Cartel.vue'
import Programacion from './components/Programacion.vue'
import Entradas from './components/Entradas.vue'
import PieDePagina from './components/PieDePagina.vue'
</script>

<template>
  <Cabecera />
  <main>
    <CuentaAtras />
    <Cartel />
    <Programacion />
    <Entradas />
  </main>
  <PieDePagina />
</template>
