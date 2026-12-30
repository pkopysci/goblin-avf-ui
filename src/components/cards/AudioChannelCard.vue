<script setup>
import { onBeforeMount, onBeforeUnmount, ref } from 'vue'
import CardWrapper from './CardWrapper.vue'
import LevelGauge from '../ui/LevelGauge.vue'
import TouchButton from '../ui/TouchButton.vue'

const props = defineProps(['channelObject', 'isMic'])
const emit = defineEmits(['setLevel', 'setMute'])

let intervalId = undefined
const tempLevel = ref(0)

onBeforeMount(() => {
  tempLevel.value = props.channelObject.Level
})

onBeforeUnmount(() => clearInterval(intervalId))

const onVolUpStart = () => {
  let newLevel = props.channelObject.Level + 3
  tempLevel.value = newLevel > 100 ? 100 : newLevel
  emit('setLevel', props.channelObject.Id, tempLevel.value)

  intervalId = setInterval(() => {
    let newLevel = props.channelObject.Level + 3
    tempLevel.value = newLevel > 100 ? 100 : newLevel
    emit('setLevel', props.channelObject.Id, tempLevel.value)
  }, 100)
}

const onVolUpEnd = () => {
  clearInterval(intervalId)
  tempLevel.value = props.channelObject.Level
  intervalId = undefined
}

const onVolDownStart = () => {
  let newLevel = props.channelObject.Level - 3
  tempLevel.value = newLevel < 0 ? 0 : newLevel
  emit('setLevel', props.channelObject.Id, tempLevel.value)

  intervalId = setInterval(() => {
    let newLevel = props.channelObject.Level - 3
    tempLevel.value = newLevel < 0 ? 0 : newLevel
    emit('setLevel', props.channelObject.Id, tempLevel.value)
  }, 100)
}

const onVolDownEnd = () => {
  clearInterval(intervalId)
  tempLevel.value = props.channelObject.Level
  intervalId = undefined
}
</script>

<template>
  <CardWrapper class="audio-channel-card flex flex-column pad-hv-20 gap-20" style="width: 90%">
    <div class="controls flex justify-space-between align-center width-100 gap-20">

      <h2 class="lg strong" style="width: 25%">{{ props.channelObject.Label }}</h2>

      <LevelGauge :level="props.channelObject?.Level" :isHorizontal="true" style="height: 20px; width: 60%" />

      <span class="buttons flex gap-20 margin-left-30">

        <button class="pad-hv-20" style="width: 75px" @mousedown="onVolDownStart" @mouseleave="onVolDownEnd"
          @mouseup="onVolDownEnd" @touchstart="onVolDownStart" @touchend="onVolDownEnd">
          <i class="fa-solid fa-volume-low" />
        </button>

        <button class="pad-hv-20" style="width: 75px" @mousedown="onVolUpStart" @mouseleave="onVolUpEnd"
          @mouseup="onVolUpEnd" @touchstart="onVolUpStart" @touchend="onVolUpEnd">
          <i class="fa-solid fa-volume-high" />
        </button>

        <TouchButton class="pad-hv-20" style="width: 75px" :class="{ 'bg-alert': props.channelObject.MuteState }"
          @touched="emit('setMute', props.channelObject.Id, !channelObject.MuteState)">
          <i class="fa-solid fa-microphone-slash" />
        </TouchButton>

      </span>
    </div>
  </CardWrapper>
</template>
