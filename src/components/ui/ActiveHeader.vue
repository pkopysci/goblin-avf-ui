<script setup>
import { ref, onBeforeMount, watch, computed } from 'vue'
import { useErrorStore } from '@/stores/errorStore'
import { useModalStore } from '@/stores/modalStore'
import { useCustomEventStore } from '@/stores/customEventStore'
import { useAudioStore } from '@/stores/audioStore'
import router from "@/router/index.js";
import TouchButton from './TouchButton.vue'

const errorStore = useErrorStore()
const modalStore = useModalStore()
const customEventStore = useCustomEventStore()
const audioStore = useAudioStore()
const micIsMuted = ref(false)

const theaterEvent = computed(() => customEventStore.getCustomEvent('theater'))
const theaterChannel = computed(() => audioStore.outputs.find(ch => ch.Tags.includes('theater')))
const pgmMuteState = computed(() =>
  theaterEvent.value?.State ? theaterChannel.value?.MuteState : audioStore.programAudio?.MuteState
)

const onSelectHelp = () => {
  modalStore.setHelpVisibility(true)
}
const onSelectErrors = () => {
  modalStore.setErrorListVisibility(true)
}
const onSelectPower = () => {
  modalStore.setShutdownConfirmationVisibility(true)
}
const onSelectMics = () => {
  router.push({ name: 'mics' })
}
const checkMics = () => {
  let newMute = false
  if (audioStore.mics.length < 1) return
  try {
    audioStore.mics.forEach((mic) => {
      if (mic.MuteState) {
        newMute = true
      }
    })
    micIsMuted.value = newMute
  } catch (err) {
    console.err('ActiveHeader.CheckMics()', err.message)
  }
}
watch(audioStore, () => {
  checkMics()
})
onBeforeMount(() => {
  checkMics()
})
</script>

<template>
  <div class="flex align-center justify-right pad-hv-10 xxl">

    <!-- <span v-if="customEventStore.activeEvents.length > 0" class="alert-a0 lg">
      <i class="fa-solid fa-icons" />
    </span> -->

    <TouchButton v-show="micIsMuted" class="border-none xxl pad-h-20 margin-0" style="background: none;"
      @touched="onSelectMics">
      <i class="fa-solid fa-microphone-slash alert-a0"></i>
    </TouchButton>

    <div class="flex gap-50 pad-hv-20 border-none margin-left-10 bg-nav xxl border-round-10">
      <TouchButton v-show="errorStore.errorsList.length > 0" class="border-none xxl pad-hv-0 margin-0"
        style="background: none;" @touched="onSelectErrors">
        <i class="fa-solid fa-circle-exclamation alert-a0"></i>
      </TouchButton>

      <TouchButton v-if="audioStore.showHeaderAudio" :class="{ 'pgm-mute-active': pgmMuteState }"
        @touched="modalStore.setProgramAudioVisibility(true)" class="border-none xxl pad-hv-0 margin-0"
        style="background: none;">
        <i class="fa-solid" :class="pgmMuteState ? 'fa-volume-mute' : 'fa-volume-high'"></i>
      </TouchButton>

      <TouchButton @touched="onSelectHelp" class="border-none xxl pad-hv-0 margin-0" style="background: none;">
        <i class="fa-solid fa-circle-question"></i>
      </TouchButton>

      <TouchButton @touched="onSelectPower" class="border-none xxl pad-hv-0 margin-0" style="background: none;">
        <i class="fa-solid fa-power-off"></i>
      </TouchButton>

    </div>
  </div>
</template>

<style scoped>
.pgm-mute-active {
  color: var(--clr-alert-a0);
  animation: fade 1000ms infinite;
  -webkit-animation: fade 2000ms infinite;
}

@keyframes fade {
  from {
    opacity: 1;
  }

  50% {
    opacity: 0.25;
  }

  to {
    opacity: 1;
  }
}

@-webkit-keyframes fade {
  from {
    opacity: 1;
  }

  50% {
    opacity: 0.25;
  }

  to {
    opacity: 1;
  }
}
</style>