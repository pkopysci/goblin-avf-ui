<script setup>
import { onBeforeMount, ref, watch } from 'vue'
import { emptyChannel, useAudioStore } from '@/stores/audioStore'
import { translateIconTag } from '@/data/translators'
import MatrixDestinationCard from './MatrixDestinationCard.vue'
import LevelGauge from '../ui/LevelGauge.vue'
import TouchButton from '../ui/TouchButton.vue'

defineEmits(['controlSelected'])
const props = defineProps({ dataObject: { type: Object, default: emptyChannel } })

const audioStore = useAudioStore()
const selectedSource = ref(emptyChannel)

const findSource = () => {
  let found = audioStore.inputs.find((x) => x.Id == props.dataObject.RoutedInput)
  selectedSource.value = found ? found : emptyChannel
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
    <TouchButton
      class="bg-surface-a10 flex flex-column flex-grow-1 align-center justify-center margin-top-15 gap-30 border-none"
      @touched="$emit('controlSelected', dataObject.Id)">
      <i :class="translateIconTag(selectedSource.Icon)" class="xxl"></i>
      <span class="lg">{{ selectedSource.Label }}</span>
    </TouchButton>

    <TouchButton class="control-button flex flex-column align-center justify-center pad-hv-10 gap-20"
      style="border-radius: 0 0 10px 10px" @touched="$emit('controlSelected', dataObject.Id)">
      <i class="fa-solid"
        :class="{ 'fa-volume-off': dataObject.MuteState, 'fa-volume-high': !dataObject.MuteState, 'alert-a0': dataObject.MuteState }" />
      <LevelGauge :level="dataObject.Level" :isHorizontal="true" style="height: 10px" />
    </TouchButton>

  </MatrixDestinationCard>
</template>
