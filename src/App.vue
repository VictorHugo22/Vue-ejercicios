<template>
  <h1>{{ titulo }}</h1>
  <p>{{ contador }}</p>
  <h2>{{ nombre }}</h2>
  <button @click="contador++">Sumar</button>
  <button @click="contador=0"> Reiniciar</button>
  <button @click="contador--">Restar</button>
  <button @click="nombre='de la cruz'">Nombre</button>

</template>

<script>
  export default {
    data() {
      return {
        titulo: "Mi primer componente",
        contador: 0,
        nombre: "Victor Hugo"
      }
    }
  }
</script>
