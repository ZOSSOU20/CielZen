<template>
  <div id="app">
      <app-meteo></app-meteo>
  </div>
</template>

<script>
import Meteo from './components/Meteo.vue'
export default {
  name: 'App',
  components: {
    'app-meteo' : Meteo
  }
}
</script>

<style>

body{
  /* background: #43c6ac;
  background: linear-gradient(to right, #f8ffae, #43c6ac); */

  background: #c9d6ff;
  background: -webkit-linear-gradient(to right, #e2e2e2, #c9d6ff);
  background: linear-gradient(to right, #e2e2e2, #c9d6ff)
}

</style>
