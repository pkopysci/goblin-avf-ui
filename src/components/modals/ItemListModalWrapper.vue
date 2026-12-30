<script setup>
import CardWrapper from '../cards/CardWrapper.vue'

defineProps(['title', 'cardStyle'])
defineEmits(['closeModal'])

</script>

<template>
  <div class="backdrop-overlay blur-overlay flex justify-center align-center width-100vw height-100vh fade-in notice"
    style="position:fixed;top:0; left:0;" @click="$emit('closeModal')">

    <CardWrapper class="width-50vw bg-surface-a0 flex align-center flex-column pad-hv-20" style="height:90vh;"
      :style="cardStyle ? cardStyle : ''" @click.stop>
      <div class="flex align-center justify-center width-100 pad-bottom-20 pad-right-10" v-if="title">
        <h2 class="lg strong">{{ title }}</h2>
      </div>

      <div class="flex-grow-1 width-100 margin-bottom-30" style="overflow-y: scroll; max-height:90%;">
        <slot></slot>
      </div>

      <button style="min-height: 90px;" @click="$emit('closeModal')" class="close-button">X</button>
    </CardWrapper>
  </div>
</template>