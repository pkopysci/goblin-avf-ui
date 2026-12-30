<script setup>
import ToggleSwitch from '../ui/ToggleSwitch.vue'
import CardWrapper from './CardWrapper.vue'

const props = defineProps(['id', 'label', 'powerState', 'hasScreen', 'gridCard'])
const emit = defineEmits(['onPower', 'onScreen'])

const onPowerToggle = () => {
  emit('onPower', props.id, !props.powerState)
}
</script>

<template>
  <CardWrapper :class="gridCard ? 'grid-card' : 'column-card'">
    <div class="title-row">
      <h2 class="strong lg">{{ label }}</h2>
      <ToggleSwitch :is-on="powerState" @on-toggle="onPowerToggle" />
    </div>

    <div v-if="hasScreen && !gridCard" class="control-row">
      <h3 class="lg">Screen</h3>

      <span>
        <button @click="$emit('onScreen', id, false)" class="pad-hv-20">
          <i class="fa-solid fa-chevron-up lg" /></button>

        <button @click="$emit('onScreen', id, true)" class="pad-hv-20">
          <i class="fa-solid fa-chevron-down lg" />
        </button>
      </span>

    </div>
  </CardWrapper>
</template>

<style scoped>
.column-card .title-row {
  display: flex;
  width: 100%;
  justify-content: space-between;
  align-items: center;
}

.column-card .control-row {
  width: 100%;
  display: flex;
  gap: 20px;
  align-items: center;
  justify-content: space-between;
}
.column-card .control-row span {
  display: flex;
  gap: 20px;
}

.grid-card .title-row {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 50px;
  flex-grow: 1;
  justify-content: space-between;
}
</style>
