<template>
  <section id="menu" class="menu">
    <h2>Nuestro Menú</h2>
    <p class="section-subtitle">Platillos preparados con amor y tradición</p>
    <div class="menu-grid">
      <div v-for="plato in platos" :key="plato.id" class="menu-card">
        <img :src="plato.imagen" :alt="plato.nombre" class="menu-img"/>
        <h3>{{ plato.nombre }}</h3>
        <p>{{ plato.descripcion }}</p>
        <span class="precio">{{ plato.precio }}</span>
      </div>
    </div>
  </section>
</template>

<script setup>
const platos = [
  { id: 1, nombre: 'Lomo al Carbón', precio: '$14.99', descripcion: 'Corte premium a las brasas con chimichurri casero', imagen: '/public/img/lomo.jpeg' },
  { id: 2, nombre: 'Sopa Criolla', precio: '$8.50', descripcion: 'Receta tradicional con vegetales frescos de temporada', imagen: '/public/img/sopa.jpg' },
  { id: 3, nombre: 'Ceviche de Camarón', precio: '$12.00', descripcion: 'Camarón fresco marinado en limón con ají y cilantro', imagen: '/public/img/ceviche.jpeg' },
  { id: 4, nombre: 'Arroz con Leche', precio: '$4.50', descripcion: 'Postre tradicional cremoso con canela y pasas', imagen: '/public/img/leche.jpg' },
  { id: 5, nombre: 'Bandeja Paisa', precio: '$16.00', descripcion: 'Plato completo con frijoles, chicharrón, aguacate y más', imagen: '/public/img/bandeja-paisa-2fp.jpg' },
  { id: 6, nombre: 'Limonada de Coco', precio: '$3.50', descripcion: 'Bebida refrescante con coco natural y limón', imagen: '/public/img/limonada-de-coco-receta-colombiana-1.jpg' },
]
</script>