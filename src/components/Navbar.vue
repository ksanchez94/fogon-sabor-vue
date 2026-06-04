<template>
  <nav class="navbar">
    <div class="navbar-brand">🔥 Fogón & Sabor</div>
    <button class="navbar-toggle" @click="menuOpen = !menuOpen">☰</button>
    <ul :class="['navbar-links', { open: menuOpen }]">
      <li><a href="#inicio">Inicio</a></li>
      <li><a href="#menu">Menú</a></li>
      <li><a href="#nosotros">Nosotros</a></li>
      <li><a href="#contacto">Contacto</a></li>
    </ul>
  </nav>
</template>

<script setup>
import { ref } from 'vue'
const menuOpen = ref(false)
</script>