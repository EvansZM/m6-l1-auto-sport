<template>
  <!-- Contenedor general de la aplicación -->
  <div class="app">
    <!-- Barra de navegación -->
    <header class="navbar">
      <!-- Nombre del proyecto -->
      <h1 class="navbar__title">AutoSport</h1>
    </header>

    <!-- Sección principal -->
    <main class="main">
      <!-- Texto introductorio -->
      <section class="hero">
        <h2 class="hero__title">Catálogo de autos deportivos</h2>
        <p class="hero__text">
          Explora algunos modelos destacados cargados dinámicamente desde un archivo JSON.
        </p>
      </section>

      <!-- Grilla de tarjetas -->
      <section class="cards">
        <!-- Recorremos el arreglo autos con v-for -->
        <CarCard
          v-for="auto in autos"
          :key="auto.id"
          :auto="auto"
        />
      </section>
    </main>
  </div>
</template>

<script setup>
// Importamos ref para crear una variable reactiva
import { ref, onMounted } from 'vue'

// Importamos el componente de tarjeta
import CarCard from './components/CarCard.vue'

// Creamos el arreglo reactivo donde se guardarán los autos
const autos = ref([])

// Función para obtener los datos del archivo JSON
const obtenerAutos = async () => {
  try {
    // Hacemos la petición al archivo ubicado en public
    const response = await fetch('/autos.json')

    // Convertimos la respuesta a JSON
    const data = await response.json()

    // Guardamos los datos en la variable reactiva
    autos.value = data
  } catch (error) {
    // Mostramos el error en consola si algo falla
    console.error('Error al cargar los autos:', error)
  }
}

// Usamos el ciclo de vida onMounted cuando el componente se monta
onMounted(() => {
  // Llamamos a la función que carga los autos
  obtenerAutos()
})
</script>

<style scoped>
/* Estilo global de la app */
.app {
  min-height: 100vh;
  background: #f3f4f6;
  font-family: Arial, sans-serif;
}

/* Barra superior */
.navbar {
  background: linear-gradient(90deg, #111111, #b91c1c);
  color: white;
  padding: 1.2rem;
  text-align: center;
}

/* Título del navbar */
.navbar__title {
  margin: 0;
}

/* Área principal */
.main {
  width: 90%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 0;
}

/* Sección introductoria */
.hero {
  text-align: center;
  margin-bottom: 2rem;
}

/* Título de la sección principal */
.hero__title {
  margin-bottom: 0.5rem;
  color: #111827;
}

/* Texto descriptivo */
.hero__text {
  color: #4b5563;
}

/* Contenedor de tarjetas */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
}
</style>