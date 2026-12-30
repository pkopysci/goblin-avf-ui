<script setup>
import { useRootStore } from '@/stores/rootStore'
import { useErrorStore } from '@/stores/errorStore'
import { useModalStore } from '@/stores/modalStore'
import ModalWrapper from './ModalWrapper.vue'

const rootStore = useRootStore()
const errorStore = useErrorStore()
const modalStore = useModalStore()

const onDone = () => {
  modalStore.setErrorListVisibility(false)
}
</script>

<template>
  <ModalWrapper @click="onDone" level="notice">
    <div class="system-errors-modal width-100 flex flex-column align-center justify-space-between height-75vh"
      @click.stop>

      <div class="header flex align-center justify-space-between pad-bottom-20 width-100 border-bottom">
        <h1>System Errors</h1>
        <span class="alert-a0 lg">Support Contact: {{ rootStore.helpNumber }}</span>
      </div>

      <ul class="flex flex-column align-center justify-space-between gap-10 lg pad-hv-10"
        style="max-height:75%; overflow-y: scroll;">
        <li v-for="error in errorStore.errorsList" :key="error.errorId">{{ error.errorMessage }}</li>
      </ul>

      <button class="close-button" @click="onDone()">X</button>
    </div>
  </ModalWrapper>
</template>