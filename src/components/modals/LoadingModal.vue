<script setup>
import ModalWrapper from './ModalWrapper.vue'
import LoadingSpinner from '@/components/ui/LoadingSpinner.vue'

defineProps(['text'])
</script>

<template>
  <ModalWrapper :level="'warning'">
    <div class="flex flex-column justify-center align-center gap-40 height-75vh">
      <h1 class="xl">{{ text }}</h1>
      <LoadingSpinner />
    </div>
  </ModalWrapper>
</template>
