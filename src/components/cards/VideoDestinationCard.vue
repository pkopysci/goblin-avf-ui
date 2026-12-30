<script setup>
import { onBeforeMount, ref, watch } from 'vue'
import { translateIconTag } from '@/data/translators'
import { emptySource } from '@/stores/videoStore'
import { useVideoStore } from '@/stores/videoStore'
import MatrixDestinationCard from './MatrixDestinationCard.vue'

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
  <MatrixDestinationCard :title="dataObject.Label">
    <button
      class="source-block flex flex-column flex-grow-1 align-center justify-center margin-top-15 gap-30 bg-surface-a10 border-none"
      @click="$emit('routeSelected', dataObject.Id)">
      <i :class="translateIconTag(selectedSource.Icon)" class="xl"></i>
      <span class="lg">{{ selectedSource.Label }}</span>
    </button>

    <button class="flex align-center justify-space-around pad-hv-20 lg" style="border-radius: 0 0 10px 10px" v-if="selectedSource.Control.length > 0" @click="$emit('controlSelected', selectedSource.Control)">
      <i class="fa-solid fa-grip lg" /> Controls
    </button>
  </MatrixDestinationCard>
</template>
