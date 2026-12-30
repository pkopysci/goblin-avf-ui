<script setup>
import { ref, watch } from 'vue'
import { emptyChannel } from '@/stores/audioStore'
import { useAudioStore } from '@/stores/audioStore'
import { useModalStore } from '@/stores/modalStore'
import { translateIconTag } from '@/data/translators'
import CardWrapper from '../cards/CardWrapper.vue'
import LevelGauge from '../ui/LevelGauge.vue'

const audioStore = useAudioStore()
const modalStore = useModalStore()
const audioChannel = ref(emptyChannel)
const tempLevel = ref(0)
let intervalId = undefined

watch(modalStore.audioDestinationControlState, () => {
  let found = audioStore.outputs.find((x) => x.Id == modalStore.audioDestinationControlState.id)
  audioChannel.value = found ? found : emptyChannel
  tempLevel.value = audioChannel.value.Level
})

const onModalClose = () => {
  modalStore.setAudioDestinationControlState(' ', false)
  clearInterval(intervalId)
}

const onSourceSelected = (id) => {
  audioStore.sendAudioRoute(id, audioChannel.value.Id)
}

const onVolUpStart = () => {
  tempLevel.value = audioChannel.value.Level + 3
  audioStore.sendOutputLevel(audioChannel.value.Id, tempLevel.value)

  intervalId = setInterval(() => {
    tempLevel.value += 3
    audioStore.sendOutputLevel(audioChannel.value.Id, tempLevel.value)
  }, 100)
}
const onVolUpStop = () => {
  clearInterval(intervalId)
  intervalId = undefined
}

const onVolDownStart = () => {
  tempLevel.value = audioChannel.value.Level - 3
  audioStore.sendOutputLevel(audioChannel.value.Id, tempLevel.value)

  intervalId = setInterval(() => {
    tempLevel.value -= 3
    audioStore.sendOutputLevel(audioChannel.value.Id, tempLevel.value)
  }, 100)
}
const onVolDownStop = () => {
  clearInterval(intervalId)
  intervalId = undefined
}
</script>

<template>
  <div class="backdrop-overlay blur-overlay flex justify-center align-center width-100vw height-100vh fade-in notice"
    @click="onModalClose" style="position:fixed; top:0; left:0;">

    <CardWrapper class="flex flex-column pad-hv-20 bg-surface-a0 border border-round-10 align-center"
      style="width:60vw; height:90vh;" @click.stop>

      <div class="flex align-center justify-center width-100 pad-bottom-30 pad-left-10">
        <h2 class="xl strong">{{ audioChannel.Label }}</h2>
      </div>

      <div class="width-100 flex flex-grow-1 align-between">
        <div class="flex flex-column flex-grow-1" style="max-height: 100%; overflow-y: scroll;">
          <button v-for="source in audioStore.inputsByTag(audioChannel.Id)" :key="source.Id" class="flex pad-hv-30 border-none gap-30 square"
            :class="{ 'bg-ok': source.Id == audioChannel.RoutedInput }"
            style="width: 95%;"
            @click="onSourceSelected(source.Id)">
            <i :class="translateIconTag(source.Icon)"></i>
            {{ source.Label }}
          </button>
        </div>

        <div class="flex justify-center gap-50 flex-grow-1 pad-20">
          <div class="height-100">
            <LevelGauge :level="audioChannel.Level" :isHorizontal="false" />
          </div>

          <div class="flex flex-column justify-space-between height-100">
            <button class="pad-hv-50 lg" :class="{ 'bg-ok': volUpActive }" @mousedown="onVolUpStart"
              @mouseleave="onVolUpStop" @mouseup="onVolDownStop" @touchstart="onVolUpStart" @touchend="onVolUpStop">
              <i class="fa-solid fa-volume-high" />
            </button>

            <button class="pad-hv-50 lg" :class="{ 'bg-ok': volDownActive }" @mousedown="onVolDownStart"
              @mouseleave="onVolDownStop" @mouseup="onVolDownStop" @touchstart="onVolDownStart"
              @touchend="onVolDownStop">
              <i class="fa-solid fa-volume-low" />
            </button>

            <button class="pad-hv-50 lg" :class="{ 'bg-alert': audioChannel.MuteState }"
              @click="audioStore.sendMuteOutput(audioChannel.Id, !audioChannel.MuteState)">
              <i class="fa-solid fa-volume-mute" />
            </button>

          </div>
        </div>
      </div>
      <button @click="onModalClose" class="close-button">X</button>

    </CardWrapper>
  </div>
</template>
