<script setup>
import { ref } from 'vue'
import { useVideoStore } from '@/stores/videoStore'
import { translateIconTag } from '@/data/translators'
import VideoDestinationCardCompact from '@/components/cards/VideoDestinationCardCompact.vue'

const videoStore = useVideoStore()
const selectedSourceId = ref('')

const onRouteRequested = (destinationId) => {
    if (!selectedSourceId.value) return
    videoStore.sendVideoRoute(selectedSourceId.value, destinationId)
}

const sourceSelected = (sourceId) => {
    selectedSourceId.value = sourceId
}

</script>

<template>
    <div class="fade-in vertical-activity flex-grow-1 pad-hv-20 flex-row flex-wrap justify-center">

        <div class="flex flex-column bg-surface-a10 md pad-hv-20 border border-round-5 height-100"
            style="width: 250px;  overflow-y: scroll;">
            <button v-for="source in videoStore.sources" :key="source.Id" :id="source.Id"
                class="flex justify-left gap-30 square pad-v-30 width-100 border-none border-bottom bg-surface-a10"
                :class="{ 'bg-ok': source.Id == selectedSourceId }" @click="sourceSelected(source.Id)">
                <i class="lg" :class="translateIconTag(source.Icon)"></i>
                {{ source.Label }}
            </button>
        </div>

        <div class="flex gap-20 flex-wrap justify-center" style="max-width:721px; overflow-y: scroll;">
            <VideoDestinationCardCompact v-for="dest in videoStore.destinations" :key="dest.Id" :dataObject="dest"
                @routeSelected="() => { onRouteRequested(dest.Id) }" />
        </div>

    </div>
</template>
