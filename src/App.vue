<template>
  <div id="app">
    <padre />
    <Contacto />
  </div>
</template>

<script>
import padre from './components/padre.vue'
import Contacto from './components/Contacto.vue'

export default {
  components: {
    padre,
    Contacto
  }
}
</script>
