<script setup>
import { onBeforeUnmount, ref } from 'vue'
import { useAudioStore } from '@/stores/audioStore'
import CardWrapper from '../cards/CardWrapper.vue'
import LevelGauge from '../ui/LevelGauge.vue'

const props = defineProps(['audioChannel', 'isMic', 'showCloseButton', 'width'])
const emit = defineEmits(['closeModal'])
const audioStore = useAudioStore()
const volDownActive = ref(false)
const volUpActive = ref(false)
let intervalId = undefined
let tempLevel = 0

onBeforeUnmount(() => {
  if (intervalId) {
    clearInterval(intervalId)
  }
})

const onModalClose = () => {
  console.log('close modal')
  emit('closeModal')
}

const onVolUpStart = (event) => {
  event.preventDefault()
  volUpActive.value = true
  //tempLevel = props.audioChannel.Level
  let newLevel = props.audioChannel.Level + 3
  tempLevel = newLevel > 100 ? 100 : newLevel
  audioStore.sendOutputLevel(props.audioChannel.Id, tempLevel)

  intervalId = setInterval(() => {
    let newLevel = props.audioChannel.Level + 3
    tempLevel = newLevel > 100 ? 100 : newLevel
    audioStore.sendOutputLevel(props.audioChannel.Id, tempLevel)
  }, 100)
}
const onVolUpStop = (event) => {
  event.preventDefault()
  volUpActive.value = false
  clearInterval(intervalId)
  intervalId = undefined
}

const onVolDownStart = (event) => {
  event.preventDefault()
  volDownActive.value = true
  //tempLevel = props.audioChannel.Level

  let newLevel = props.audioChannel.Level - 3
  tempLevel = newLevel < 0 ? 0 : newLevel
  audioStore.sendOutputLevel(props.audioChannel.Id, tempLevel)

  intervalId = setInterval(() => {
    let newLevel = props.audioChannel.Level - 3
    tempLevel = newLevel < 0 ? 0 : newLevel
    audioStore.sendOutputLevel(props.audioChannel.Id, tempLevel)
  }, 100)
}
const onVolDownStop = (event) => {
  event.preventDefault()
  volDownActive.value = false
  clearInterval(intervalId)
  intervalId = undefined
}
</script>

<template>
  <div
  class="backdrop-overlay blur-overlay flex justify-center align-center width-100vw height-100vh fade-in notice"
  style="position:fixed; top:0; left:0;"
  @click="onModalClose">
    <CardWrapper
    :style="{ width: width ? width : '100%', height: '90%' }"
    class="flex flex-column align-center pad-hv-20 bg-surface-a0"
    @click.stop>
      <h2 style="margin-bottom: 15px" class="lg strong">{{ audioChannel.Label }}</h2>
      <div class="flex justify-center gap-50 flex-grow-1 pad-20">
        <div class="gauge-col">
          <LevelGauge :level="audioChannel.Level" :isHorizontal="false" />
        </div>
        <div class="flex flex-column justify-space-between height-100">
          <button
          class="pad-hv-50 lg"
          :class="{ 'bg-ok': volUpActive }"
          @mousedown="onVolUpStart($event)"
          @mouseleave="onVolUpStop($event)"
          @mouseup="onVolDownStop($event)"
          @touchstart="onVolUpStart($event)"
          @touchend="onVolUpStop($event)">
            <i class="fa-solid fa-volume-high" />
          </button>
          <button
          class="pad-hv-50 lg"
          :class="{ 'bg-ok': volDownActive }"
          @mousedown="onVolDownStart($event)"
          @mouseleave="onVolDownStop($event)"
          @mouseup="onVolDownStop($event)"
          @touchstart="onVolDownStart($event)"
          @touchend="onVolDownStop($event)">
            <i class="fa-solid fa-volume-low" />
          </button>
          <button 
          class="pad-hv-50 lg"
          :class="{ 'bg-alert': audioChannel.MuteState }"
          @click="audioStore.sendMuteOutput(audioChannel.Id, !audioChannel.MuteState)">
            <i class="fa-solid fa-volume-mute" />
          </button>
        </div>
      </div>
      <button v-if="showCloseButton" @click="onModalClose" class="close-button margin-30">X</button>
    </CardWrapper>
  </div>
</template>