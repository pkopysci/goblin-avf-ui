<script setup>
import { useAudioStore } from '@/stores/audioStore'
import TouchButton from '@/components/ui/TouchButton.vue'

const audioStore = useAudioStore()

const onRouteSource = (sourceId, destId) => {
    audioStore.sendAudioRoute(sourceId, destId)
}

</script>

<template>
    <div class="flex flex-column flex-grow-1 fade-in" style=" max-height: 570px; overflow-y: scroll;">
        <div
        v-for="output in audioStore.outputs"
        :key="output.Id"
        class="flex gap-10 pad-hv-20 align-center"
        style="border-bottom: solid 1px var(--clr-surface-tonal-a10); border-radius: 0;">

            <span class="flex-grow-1 justify-left" style="font-size: 1.5rem">{{ output.Label }}</span>
            <div class="flex gap-10">
                <TouchButton
                v-for="input in audioStore.inputs"
                :key="input.Id"
                :is-active="output.RoutedInput === input.Id"
                @touched="onRouteSource(input.Id, output.Id)"
                style="width: 90px; height: 60px;">
                    {{ input.Label }}
                </TouchButton>
            </div>

        </div>
    </div>
</template>