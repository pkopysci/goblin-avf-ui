<script setup>
import { ref } from 'vue'

defineProps({selected: {type: Boolean, default: false}})

const isActive = ref(false)

const onDown = () => {
    isActive.value = true
}

const onUp = () => {
    isActive.value = false
}
</script>

<template>
  <button
  class="bg-none border-none square flex align-center justify-left gap-20 pad-hv-20 height-95"
    @mousedown="onDown()"
    @mouseleave="onUp()"
    @mouseup="onUp()"
    @touchstart="onDown()"
    @touchend="onUp()"
    :style="[isActive || selected ? { background: 'var(--active-color)' } : {}]"
  >
    <slot></slot>
  </button>
</template>
