<script setup>
import { useRootStore } from '@/stores/rootStore'
import { useVideoStore } from '@/stores/videoStore'
import { useAudioStore } from '@/stores/audioStore'
import { useModalStore } from '@/stores/modalStore'
import ModalWrapper from './ModalWrapper.vue'

const modalStore = useModalStore()
const videoStore = useVideoStore()
const audioStore = useAudioStore()
const rootStore = useRootStore()

const onDone = () => {
  modalStore.setHelpVisibility(false)
}
</script>

<template>
  <ModalWrapper @click="onDone" level="notice">
    <div class="system-info-modal width-100 height-75vh flex flex-column align-center justify-center gap-20" @click.stop>
      <div class="info-content">
        <div class="width-100 height-100 flex flex-column justify-center align-center gap-10 border-right">
          <h1 class="xl">{{ rootStore.roomName }}</h1>
          <p class="alert-a0 lg">Support Contact: {{ rootStore.helpNumber }}</p>
        </div>
        <div class="flex flex-column justify-center pad-hv-20 gap-15 lg">
          <p><span class="strong lg">Interface:</span> {{ rootStore.uiModel }}</p>
          <p v-if="videoStore.avrRouters.length > 0">
            <span class="strong lg">AV Router:</span> {{ videoStore.avrRouters[0].Label }}
          </p>
          <p v-if="audioStore.audioDevices.length > 0">
            <span class="strong lg">Audio DSP:</span> {{ audioStore.audioDevices[0].Model }}
          </p>
          <h2 v-if="videoStore.displays.length > 0" class="strong lg">Displays:</h2>
          <div class="width-100 bg-surface-a20 flex justify-space-between pad-hv-10" v-if="videoStore.displays.length > 0">
              <h3 class="strong width-50">Name</h3>
              <h3 class="strong width-50">Model</h3>
            </div>
            <div class="width-100" style="overflow-y: scroll; max-height: 230px;" v-if="videoStore.displays.length > 0">
            <div class="width-100 flex pad-bottom-10" v-for="display in videoStore.displays" :key="display.Id">
                <p class="width-50">{{ display.Label }}</p>
                <p class="width-50">{{ display.Model }}</p>
            </div>
          </div>
        </div>
      </div>
      <button class="close-button" @click="onDone()">X</button>
    </div>
  </ModalWrapper>
</template>

<style scoped>
.info-content {
  width: 100%;
  height: 80%;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
}
</style>
