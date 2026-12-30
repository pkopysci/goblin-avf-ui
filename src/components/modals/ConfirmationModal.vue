<script setup>
import { useRootStore } from '@/stores/rootStore';
import ModalWrapper from './ModalWrapper.vue'

defineProps(['title', 'message', 'confirmText', 'cancelText'])
defineEmits(['confirm', 'cancel'])

const rootStore = useRootStore()

</script>

<template>
  <ModalWrapper level="notice">
    <div v-if="rootStore.isPortrait" class="flex flex-column align-center gap-20 height-75vh">
      <h1 class="lg">{{ title }}</h1>
      <button @click="$emit('confirm')" class="bg-alert strong pad-hv-30 margin-20"
          style="min-width: 200px;">{{ confirmText }}
      </button>
      <button @click="$emit('cancel')" class="pad-hv-30 margin-20"
          style="min-width: 200px;">{{ cancelText }}
      </button>
    </div>

    <div v-else class="flex flex-column justify-center align-center gap-20 height-75vh">
      <h1 class="xxl">{{ title }}</h1>
      <p class="xl">{{ message }}</p>
      <div class="margin-top-30">
        <button @click="$emit('confirm')" class="bg-alert strong pad-hv-30 margin-20"
          style="min-width: 200px;">{{ confirmText }}</button>
        <button @click="$emit('cancel')" class="pad-hv-30 margin-20"
          style="min-width: 200px;">{{ cancelText }}</button>
      </div>
    </div>
  </ModalWrapper>
</template>