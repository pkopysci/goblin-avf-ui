<script setup>
import { onBeforeMount, onBeforeUnmount, ref } from 'vue'
import { emptyChannel, useAudioStore } from '@/stores/audioStore'
import PortraitHeader from '@/components/PortraitHeader.vue'
import LevelGauge from '@/components/ui/LevelGauge.vue'
import DiningItemListModal from '@/components/modals/dining/DiningItemListModal.vue'

const audioStore = useAudioStore()
const volDownActive = ref(false)
const volUpActive = ref(false)
const showList = ref(false)
let audioChannel = ref(emptyChannel)
let intervalId = undefined
let tempLevel = 0

onBeforeMount(() => {
    audioChannel.value = audioStore.outputs.length > 0 ? audioStore.outputs[0] : emptyChannel
})

onBeforeUnmount(() => {
    if (intervalId) {
        clearInterval(intervalId)
    }
})

const onMenuSelected = () => showList.value = true
const onMenuClosed = () => showList.value = false
const onSelectItem = (item) => {
    audioChannel.value = item
    showList.value = false
}

const onVolUpStart = (event) => {
    event.preventDefault()
    volUpActive.value = true
      let newLevel = audioChannel.value.Level + 3
      tempLevel = newLevel > 100 ? 100 : newLevel
      audioStore.sendOutputLevel(audioChannel.value.Id, tempLevel)

    intervalId = setInterval(() => {
        let newLevel = audioChannel.value.Level + 3
        tempLevel = newLevel > 100 ? 100 : newLevel
        audioStore.sendOutputLevel(audioChannel.value.Id, tempLevel)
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
      let newLevel = audioChannel.value.Level - 3
      tempLevel = newLevel < 0 ? 0 : newLevel
      audioStore.sendOutputLevel(audioChannel.value.Id, tempLevel)

    intervalId = setInterval(() => {
        let newLevel = audioChannel.value.Level - 3
        tempLevel = newLevel < 0 ? 0 : newLevel
        audioStore.sendOutputLevel(audioChannel.value.Id, tempLevel)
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
    <DiningItemListModal
    v-show="showList"
    :title="'Select a Zone'"
    :itemList="audioStore.outputs"
    @on-close="onMenuClosed"
    @onItemSelect="onSelectItem($event)"/>

    <div class="flex flex-column flex-grow-1 fade-in">
        <PortraitHeader :selectedLabel="audioChannel.Label" @onMenuSelect="onMenuSelected" />
        <div class="flex justify-center gap-50 flex-grow-1 pad-hv-20">
            <div class="gauge-col">
                <LevelGauge :level="audioChannel.Level" :isHorizontal="false" />
            </div>
            <div class="flex flex-column justify-space-between height-100">
                <button class="pad-hv-30 lg" :class="{ 'bg-ok': volUpActive }" @mousedown="onVolUpStart($event)"
                    @mouseleave="onVolUpStop($event)" @mouseup="onVolDownStop($event)"
                    @touchstart="onVolUpStart($event)" @touchend="onVolUpStop($event)">
                    <i class="fa-solid fa-volume-high" />
                </button>
                <button class="pad-hv-30 lg" :class="{ 'bg-ok': volDownActive }" @mousedown="onVolDownStart($event)"
                    @mouseleave="onVolDownStop($event)" @mouseup="onVolDownStop($event)"
                    @touchstart="onVolDownStart($event)" @touchend="onVolDownStop($event)">
                    <i class="fa-solid fa-volume-low" />
                </button>
                <button class="pad-hv-30 lg" :class="{ 'bg-alert': audioChannel.MuteState }"
                    @click="audioStore.sendMuteOutput(audioChannel.Id, !audioChannel.MuteState)">
                    <i class="fa-solid fa-volume-mute" />
                </button>
            </div>
        </div>
    </div>
</template>