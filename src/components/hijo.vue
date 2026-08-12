<template>
  <div>
    <p>{{ mensaje }}</p>
    <nieto mensaje="Hola nieto desde el abuelo"/>
  </div>
</template>

<script>
import nieto from './nieto.vue'
  
export default {
  props: ['mensaje'],
  components: {
    nieto
  }
}
</script>