<script setup>
import { onBeforeMount, ref, watch } from 'vue'
import { translateIconTag } from '@/data/translators'
import { emptySource } from '@/stores/videoStore'
import { useVideoStore } from '@/stores/videoStore'
import MatrixDestinationCard from './MatrixDestinationCard.vue'
import CardWrapper from './CardWrapper.vue';
import TouchButton from '../ui/TouchButton.vue'

const props = defineProps(['dataObject'])
defineEmits(['routeSelected', 'controlSelected'])

const videoStore = useVideoStore()
const selectedSource = ref(emptySource)

const findSource = () => {
    let foundSource = videoStore.sources.find((x) => x.Id === props.dataObject?.CurrentSourceId)
    if (foundSource) {
        selectedSource.value = foundSource
    }
}

onBeforeMount(() => {
    findSource()
})

watch(props.dataObject, () => {
    findSource()
})
</script>

<template>
    <TouchButton @touched="$emit('routeSelected', dataObject.Id)"
        class="flex flex-column align-center justify-center bg-surface-a10 border border-round-10 gap-40"
        style="min-height:225px; width: 225px">
        <h2 class="strong">{{ dataObject.Label }}</h2>
        <i :class="translateIconTag(selectedSource.Icon)" class="lg"></i>
        <span>{{ selectedSource.Label }}</span>
        <!-- <button
                class="source-block flex flex-column align-center justify-center margin-top-15 gap-30 bg-surface-a10 border-none"
                @click="$emit('routeSelected', dataObject.Id)">
            </button> -->
    </TouchButton>
</template>
