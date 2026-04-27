<script setup>
import { useOnlineStatus } from '../composables/useOnlineStatus'

const { isOnline } = useOnlineStatus()
</script>


<template>
  <div v-if="!isOnline" class="offline-banner">
    Você está offline. Algumas funcionalidades podem estar indisponíveis.
  </div>
</template>



<style scoped>
.offline-banner {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: #c2410c;          /* laranja escuro de alerta */
  color: white;
  text-align: center;
  padding: 10px;
  font-size: 0.95rem;
  z-index: 9999;
  box-shadow: 0 2px 8px rgba(0,0,0,0.3);
}
</style>







