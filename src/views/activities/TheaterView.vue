<script setup>
import { ref, watch, computed } from 'vue'
import { emptyChannel, useAudioStore } from '@/stores/audioStore';
import { useCustomEventStore } from '@/stores/customEventStore';
import VerticalChannelCard from '@/components/cards/VerticalChannelCard.vue';

const audioStore = useAudioStore()
const eventStore = useCustomEventStore()

const theaterChannel = ref(emptyChannel)

const theaterEvent = computed(() => eventStore.getCustomEvent('theater'))
const audioFormatEvent = computed(() => eventStore.getCustomEvent('audio-format'))

watch(
  () => audioStore.outputs,
  (outputs) => {
    theaterChannel.value = outputs.find(ch => ch.Tags.includes('theater')) ?? emptyChannel
  },
  { immediate: true }
)

</script>

<template>
    <div class="fade-in flex align-center gap-20 flex-grow-1 flex-row justify-space-around pad-hv-30">
        <div class="flex flex-column align-center justify-space-around" style="height:100%">
            <div class="flex flex-column gap-20 align-center">
                <h2 class="lg">Theater Mode</h2>
                <span class="flex gap-10">
                    <button
                    class="theater-button"
                    :class="{ 'bg-ok': theaterEvent.State === true }"
                    @click="eventStore.sendEventChange('theater', true)">
                        Enable
                    </button>
                    <button
                    class="theater-button"
                    :class="{ 'bg-ok': theaterEvent.State === false }"
                    @click="eventStore.sendEventChange('theater', false)">
                        Disable
                    </button>
                </span>
            </div>

            <div class="flex flex-column gap-20 align-center">
                <h2 class="lg">Surround Sound</h2>
                <span class="flex gap-10">
                    <button
                    class="theater-button"
                    :class="{ 'bg-ok': audioFormatEvent.State === true }"
                    @click="eventStore.sendEventChange('audio-format', true)">
                        7.1
                    </button>
                    <button
                    class="theater-button"
                    :class="{ 'bg-ok': audioFormatEvent.State === false }"
                    @click="eventStore.sendEventChange('audio-format', false)">
                        5.1
                    </button>
                </span>
            </div>
        </div>

        <VerticalChannelCard :audioChannel="theaterChannel" :width="'300px'"/>
    </div>
</template>

<style scoped>
.theater-button {
    width: 150px;
    height: 150px;
    font-size: 2rem;
}
</style>