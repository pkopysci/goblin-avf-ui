<script setup>
import Vue3Slider from 'vue3-slider'
import CardWrapper from './CardWrapper.vue'
import ToggleSwitch from '../ui/ToggleSwitch.vue'
import { onBeforeMount, onBeforeUnmount, ref, watch } from 'vue'

const props = defineProps(['lightingItem', 'isZone'])
const emit = defineEmits(['setLoad', 'setActive'])
const tempLevel = ref(0)
const dragging = ref(false)
let intervalId = undefined

onBeforeMount(() => {
  if (props.isZone) {
    tempLevel.value = props.lightingItem.Load
  }
})

onBeforeUnmount(() => clearInterval(intervalId))
watch(props.lightingItem, () => {
  if (!dragging.value) {
    tempLevel.value = props.lightingItem.Load
  }
})

const onDragStart = () => {
  dragging.value = true
  intervalId = setInterval(() => {
    emit('setLoad', props.lightingItem.ControlId, props.lightingItem.Id, tempLevel.value)
  }, 100)
}

const onDragEnd = () => {
  clearInterval(intervalId)
  tempLevel.value = props.lightingItem.Load
}

const onZoneStateToggle = () => {
  let load = tempLevel.value > 0 ? 0 : 100
  emit('setLoad', props.lightingItem.ControlId, props.lightingItem.Id, load)
}

const onSceneselect = () => {
  emit('setActive', props.lightingItem.ControlId, props.lightingItem.Id)
}
</script>

<template>
  <CardWrapper class="flex align-center justify-space-between pad-hv-20 gap-20" style="width:75%;">
    <h2 class="lg">{{ lightingItem.Label }}</h2>
    <Vue3Slider
      v-if="isZone"
      v-model="tempLevel"
      alwaysShowHandle
      color="var(--clr-light-a0)"
      trackColor="var(--clr-surface-a0)"
      width="50%"
      :min="0"
      :max="100"
      :step="1"
      :height="7"
      :handleScale="2.5"
      @drag-start="onDragStart"
      @drag-end="onDragEnd"
    />

    <ToggleSwitch v-if="isZone" @on-toggle="onZoneStateToggle" :isOn="tempLevel > 0" />
    <ToggleSwitch v-else @on-toggle="onSceneselect" :isOn="lightingItem.Set" />
  </CardWrapper>
</template>
