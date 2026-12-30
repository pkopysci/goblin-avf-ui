<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useRootStore } from '@/stores/rootStore'
import LoadingModal from '@/components/modals/LoadingModal.vue'

const rootStore = useRootStore()
const datetime = ref(new Date())
const loading = ref(true)
const pressed = ref(false)

let intervalId = undefined

onMounted(() => {
  intervalId = setInterval(() => {
    datetime.value = new Date()
  }, 60000)

  setTimeout(() => {
    loading.value = false
  }, 10000)
})

onUnmounted(() => {
  clearInterval(intervalId)
})

function onStartSession() {
  pressed.value = true
  rootStore.requestUseStateChange(true)
}
</script>

<template>
  <Transition>
    <LoadingModal :text="'Shutting Down...'" v-show="loading" />
  </Transition>
  <div class="flex flex-column flex-grow-1 height-100vh" @click="onStartSession">
    <div v-show="pressed" class="ripple-effect"></div>
    <div class="flex flex-column gap-15 pad-hv-20">
      <h1 :class="rootStore.isPortrait ? 'lg' :'xxl' ">{{ rootStore.roomName }}</h1>
      <h2 :class="rootStore.isPortrait ? 'md' : 'xl'">
        {{ datetime.toLocaleString('en-US', { hour: 'numeric', minute: 'numeric', hour12: true }) }}
      </h2>
      <h3 :clas="rootStore.isPortrait ? 'md' : 'lg'">{{ datetime.toDateString() }}</h3>
    </div>
    <div class="flex flex-column flex-grow-1 align-center justify-even">
      <i class="fa-solid fa-power-off ok size-7"></i>
      <p class="xl">Touch to Start</p>
    </div>
  </div>
</template>

<style scoped>
.ripple-effect {
  position: absolute;
  border-radius: 50%;
  left: 25vw;
  top: 10vh;
  height: 50vw;
  width: 50vw;
  margin: auto;
  background: var(--clr-surface-a10);
  animation-name: ripple;
  animation-duration: 1s;
  animation-iteration-count: 1;
  opacity: 0;
}
@keyframes ripple {
  0% {
    opacity: 1;
    transform: scale(0);
  }
  50% {
    opacity: 0;
    transform: scale(1);
  }
  100% {
    opacity: 0;
  }
}
</style>
