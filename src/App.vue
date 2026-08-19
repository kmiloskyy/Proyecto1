<template>
  <div id="app">
    <padre />
    <Contacto />
    <tareas />
  </div>
</template>

<script>
import padre from './components/padre.vue'
import Contacto from './components/Contacto.vue'
import Tareas from './components/Tareas.vue'

export default {
  components: {
    padre,
    Contacto,
    Tareas
  }
}
</script>
