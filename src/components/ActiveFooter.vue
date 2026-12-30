<script setup>
import { ref, onBeforeUnmount } from 'vue'
import { useAudioStore } from '@/stores/audioStore'
import { useVideoStore } from '@/stores/videoStore'
import LevelGauge from './ui/LevelGauge.vue'
import TouchButton from './ui/TouchButton.vue'

const audioStore = useAudioStore()
const videoStore = useVideoStore()
const volDownActive = ref(false)
const volUpActive = ref(false)
let tempLevel = 0
let intervalId = undefined

onBeforeUnmount(() => {
  if (intervalId) {
    clearInterval(intervalId)
  }
})

const onMuteToggle = () => {
  if (!audioStore.programAudio) return
  audioStore.sendMuteOutput(audioStore.programAudio.Id, !audioStore.programAudio.MuteState)
}

const onVolUpStart = () => {
  volUpActive.value = true

  if (!audioStore.programAudio) return

  tempLevel = audioStore.programAudio.Level + 3
  audioStore.sendOutputLevel(audioStore.programAudio.Id, tempLevel)

  intervalId = setInterval(() => {
    tempLevel += 3
    audioStore.sendOutputLevel(audioStore.programAudio.Id, tempLevel)
  }, 100)
}

const onVolUpStop = () => {
  volUpActive.value = false
  clearInterval(intervalId)
  intervalId = undefined
}

const onVolDownStart = () => {
  volDownActive.value = true

  if (!audioStore.programAudio) return

  tempLevel = audioStore.programAudio.Level - 3
  audioStore.sendOutputLevel(audioStore.programAudio.Id, tempLevel)

  intervalId = setInterval(() => {
    tempLevel -= 3
    audioStore.sendOutputLevel(audioStore.programAudio.Id, tempLevel)
  }, 100)
}
const onVolDownStop = () => {
  volDownActive.value = false
  clearInterval(intervalId)
  intervalId = undefined
}
</script>

<template>

  <div class="margin-auto flex justify-space-between align-center gap-50 width-100 pad-hv-20" style="width: 90%;">
    <div class="flex gap-20">
      <TouchButton
      @touched="videoStore.sendGlobalVideoFreeze(!videoStore.globalFreezeActive)"
      class="pad-hv-20"
      :class="{ 'bg-ok': videoStore.globalFreezeActive }"
      style="min-width: 150px;">
        Freeze
    </TouchButton>
      <TouchButton
      @touched="videoStore.sendGlobalVideoBlank(!videoStore.globalBlankActive)"
      class="pad-hv-20"
      :class="{ 'bg-ok': videoStore.globalBlankActive }"
      style="min-width: 150px;">Blank</TouchButton>
    </div>

    <div class="flex align-center gap-20 flex-grow-1">
      <TouchButton class="bg-none border-none pad-hv-20"
        :class="{ 'alert': audioStore.programAudio && audioStore.programAudio.MuteState }"  @touched="onMuteToggle">
        <i class="fa-solid fa-volume-mute xl"></i>
      </TouchButton>

      <button class="bg-none border-none pad-hv-20" @mousedown="onVolDownStart()" @mouseleave="onVolDownStop()"
        @mouseup="onVolDownStop()" @touchstart="onVolDownStart()" @touchend="onVolDownStop()">
        <i class="fa-solid fa-volume-low xl"></i>
      </button>

      <LevelGauge is-horizontal="true" :level="audioStore.programAudio ? audioStore.programAudio.Level : 50"
        style="width: 50%; height: 20px; flex-grow: 1;" />

      <button class="bg-none border-none pad-hv-20" @mousedown="onVolUpStart()" @mouseleave="onVolUpStop()"
        @mouseup="onVolDownStop()" @touchstart="onVolUpStart()" @touchend="onVolUpStop()">
        <i class="fa-solid fa-volume-high xl"></i>
      </button>
    </div>
  </div>
</template>
