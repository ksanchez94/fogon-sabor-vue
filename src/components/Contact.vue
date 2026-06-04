<template>
  <section id="contacto" class="contact">
    <h2>Contáctanos</h2>
    <p class="section-subtitle">¿Reservaciones o consultas? Escríbenos</p>

    <div v-if="enviado" class="success-message">
      ✅ ¡Mensaje enviado! Nos pondremos en contacto pronto.
    </div>

    <form v-else class="contact-form" @submit.prevent="handleSubmit">
      <div class="form-group">
        <label>Nombre *</label>
        <input
          v-model="form.nombre"
          type="text"
          placeholder="Tu nombre completo"
          :class="{ 'input-error': errores.nombre }"
          @input="limpiarError('nombre')"
        />
        <span v-if="errores.nombre" class="error">{{ errores.nombre }}</span>
      </div>

      <div class="form-group">
        <label>Email *</label>
        <input
          v-model="form.email"
          type="email"
          placeholder="tu@email.com"
          :class="{ 'input-error': errores.email }"
          @input="limpiarError('email')"
        />
        <span v-if="errores.email" class="error">{{ errores.email }}</span>
      </div>

      <div class="form-group">
        <label>Mensaje *</label>
        <textarea
          v-model="form.mensaje"
          placeholder="¿En qué podemos ayudarte?"
          rows="5"
          :class="{ 'input-error': errores.mensaje }"
          @input="limpiarError('mensaje')"
        />
        <span v-if="errores.mensaje" class="error">{{ errores.mensaje }}</span>
      </div>

      <button type="submit" class="btn-primary">Enviar Mensaje</button>
    </form>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'

const enviado = ref(false)
const form = reactive({ nombre: '', email: '', mensaje: '' })
const errores = reactive({ nombre: '', email: '', mensaje: '' })

const limpiarError = (campo) => { errores[campo] = '' }

const validar = () => {
  let valido = true
  if (!form.nombre.trim()) { errores.nombre = 'El nombre es obligatorio'; valido = false }
  if (!form.email.trim()) {
    errores.email = 'El email es obligatorio'; valido = false
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    errores.email = 'Ingresa un email válido'; valido = false
  }
  if (!form.mensaje.trim()) {
    errores.mensaje = 'El mensaje es obligatorio'; valido = false
  } else if (form.mensaje.trim().length < 10) {
    errores.mensaje = 'Mínimo 10 caracteres'; valido = false
  }
  return valido
}

const handleSubmit = () => {
  if (validar()) {
    enviado.value = true
    form.nombre = ''; form.email = ''; form.mensaje = ''
  }
}
</script>