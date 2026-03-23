<template>
  <!-- Tarjeta individual de un auto -->
  <article class="card">
    <!-- Imagen del auto -->
    <img :src="auto.imagen" :alt="`${auto.marca} ${auto.modelo}`" class="card__image" />

    <!-- Contenido textual de la tarjeta -->
    <div class="card__body">
      <!-- Título con marca y modelo -->
      <h2 class="card__title">{{ auto.marca }} {{ auto.modelo }}</h2>

      <!-- Año del vehículo -->
      <p class="card__text">Año: {{ auto.anio }}</p>
    </div>
  </article>
</template>

<script setup>
// Definimos las props que recibe el componente
defineProps({
  // La prop auto será un objeto con la información de cada vehículo
  auto: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
/* Contenedor principal de la tarjeta */
.card {
  background: white;
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.12);
  transition: transform 0.3s ease;
}

/* Efecto al pasar el mouse */
.card:hover {
  transform: translateY(-6px);
}

/* Imagen de la tarjeta */
.card__image {
  width: 100%;
  height: 180px;
  object-fit: cover;
  display: block;
}

/* Cuerpo de la tarjeta */
.card__body {
  padding: 1rem;
}

/* Título del auto */
.card__title {
  margin: 0 0 0.5rem 0;
  font-size: 1.2rem;
  color: #111827;
}

/* Texto de apoyo */
.card__text {
  margin: 0;
  color: #4b5563;
}
</style>