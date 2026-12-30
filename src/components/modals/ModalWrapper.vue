<script setup>
import { useSecurityStore } from '@/stores/securityStore';
defineProps(['level', 'style'])
const securityStore = useSecurityStore()
</script>

<template>
  <div
  class="backdrop-overlay blur-overlay flex justify-center align-center width-100vw height-100vh fade-in"
  :class="level" style="position:fixed; top:0; left:0;"
  @click="
      ($event) => {
        $event.stopPropagation()
        securityStore.resetTimer()
      }
    ">
    <div class="width-100vw bg-surface-a0 pad-hv-20 border-top border-bottom" :style="style ? style : ''">
      <slot></slot>
    </div>
  </div>
</template>
