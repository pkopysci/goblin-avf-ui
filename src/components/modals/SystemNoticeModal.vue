<script setup>
import ModalWrapper from './ModalWrapper.vue'
import { useRootStore } from '@/stores/rootStore';

defineProps(['icon', 'title', 'message'])
const rootStore = useRootStore()
</script>

<template>
  <div
  v-if="rootStore.isPortrait"
  class="flex flex-column height-100vh pad-hv-20 gap-30 bg-surface-a0 align-center"
  style="padding-top: 5rem;">
    <i :class="icon" class="lg"></i>
    <h1 class="lg">{{ title }}</h1>
    <p class="flex align-center" style="font-size: 1.7rem; margin-top:30px;">
      Please contact support at
    </p>
    <span class="lg" style="color: var(--clr-alert-a0)">{{ rootStore.helpNumber }}</span>
  </div>

  <ModalWrapper v-else level="error">
    <div class="system-notice-modal-content height-75vh flex flex-column align-center justify-center gap-10">
      <i :class="icon" class="xl"></i>
      <h1 class="xl">{{ title }}</h1>
      <p class="lg">{{ message }}</p>
    </div>
  </ModalWrapper>
</template>