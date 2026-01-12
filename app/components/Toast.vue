<!-- app/components/Toast.vue -->
<script setup lang="ts">
import { useToastStore } from "../stores/pinia-toast";
const toast = useToastStore();

// Auto-hide after 3 seconds
watch(
  () => toast.visible,
  (visible) => {
    if (visible) setTimeout(() => toast.hide(), 3000);
  }
);
</script>

<template>
  <transition name="fade">
    <div
      v-if="toast.visible"
      :class="[
        'fixed top-5 right-5 px-4 py-2 rounded shadow-lg text-white',
        toast.type === 'success' ? 'bg-green-500' : 'bg-red-500',
      ]"
    >
      {{ toast.message }}
    </div>
  </transition>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
