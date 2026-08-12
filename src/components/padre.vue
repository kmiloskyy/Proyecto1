<template>
  <div>
    <hijo mensaje="Hola desde el padre" />
    <hijo2 mensaje2="Hola hijo2 desde el padre" />
  </div>
</template>
<script>
import hijo from './hijo.vue'
import hijo2 from './hijo2.vue'
export default {
  components: {
    hijo,
    hijo2
  }
}
</script>


