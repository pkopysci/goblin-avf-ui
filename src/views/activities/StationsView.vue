<script setup>
import CardWrapper from '@/components/cards/CardWrapper.vue';
import { useVideoStore } from '@/stores/videoStore';
import { useToast } from 'vue-toastification';

const videoStore = useVideoStore()
const toast = useToast()

const sendToAll = (tag) => {
    videoStore.stationDisplays.forEach(display => {
        let index = display.Inputs.findIndex(x => x.Tags.includes(tag))
        if (index < 0) {
            console.error(`StationView.sendToAll() - no ${tag} input found for ${display.Id}`)
        } else {
            videoStore.sendDisplayInputChange(display.Id, display.Inputs[index].Id)
        }
    })
}

const onAllLectern = () => {
    sendToAll('lectern')
    toast.info('Setting all to lectern...')
}

const onAllStation = () => {
    sendToAll('station')
    toast.info('Setting all to station...')
}

const onSetDisplayInput = (id, inputId, displayLabel, inputLabel) => {
    videoStore.sendDisplayInputChange(id, inputId)
    toast.info(`Setting ${displayLabel} to ${inputLabel}...`)
}
</script>

<template>
    <div class="fade-in vertical-activity">
        <div class="flex gap-20">
            <button class="pad-hv-20" @click="onAllLectern">All Lectern</button>
            <button class="pad-hv-20" @click="onAllStation">All Station</button>
        </div>
        <CardWrapper
        v-for="display in videoStore.stationDisplays"
        :key="display.Id"
        class="column-card flex justify-space-between"
        style="flex-direction: row;">
            <h2 class="strong lg">{{ display.Label }}</h2>
            <span class="flex gap-20">
                <button
                v-for="input in display.Inputs"
                :key="input.Id"
                class="pad-hv-20"
                :class="{'bg-ok': input.Selected}"
                @click="onSetDisplayInput(display.Id, input.Id, display.Label, input.Label)">
                    {{ input.Label }}
                </button>
            </span>
        </CardWrapper>
    </div>
</template>