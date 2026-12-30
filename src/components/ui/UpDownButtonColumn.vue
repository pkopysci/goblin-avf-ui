<script setup>
defineProps(['topButtonText', 'buttonsLabel', 'hideTopButton'])
const emit = defineEmits([
  'upPressed',
  'upReleased',
  'downPressed',
  'downReleased',
  'topButtonPresssed',
  'upClick',
  'downClick'
])

const onUpPress = () => {
  emit('upPressed')
}

const onUpRelease = () => {
  emit('upReleased')
}

const onDownPress = () => {
  emit('downPressed')
}

const onDownRelease = () => {
  emit('downReleased')
}

const onUpClick = (event) => {
  if (event.pointerType !== 'mouse') return
  emit('upClick')
}

const onDownClick = (event) => {
  if (event.pointerType !== 'mouse') return
  emit('downClick')
}
</script>

<template>
  <div class="flex flex-column align-center justify-space-between gap-10">
    <button style="width: 100px; height: 100px;" v-if="!hideTopButton" @click="$emit('topButtonPresssed')">{{ topButtonText
    }}</button>

    <button
    style="width: 100px; height: 100px;"
    @touchstart="onUpPress"
    @touchend="onUpRelease"
    @click="onUpClick">
      <i class="fa-solid fa-chevron-up" />
    </button>

    <h3 class="lg">{{ buttonsLabel }}</h3>

    <button
    style="width: 100px;
    height: 100px;"
    @touchstart="onDownPress"
    @touchend="onDownRelease"
    @click="onDownClick">
      <i class="fa-solid fa-chevron-down" />
    </button>
  </div>
</template>