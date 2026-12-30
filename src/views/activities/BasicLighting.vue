<script setup>
import { onBeforeMount, ref } from 'vue'
import { useLightingStore } from '@/stores/lightingStore'
import LightingControlCard from '@/components/cards/LightingControlCard.vue'
import { useToast } from 'vue-toastification'

const lightingStore = useLightingStore()
const scenesSelected = ref(true)
const showMenu = ref(true)
const toast = useToast()

onBeforeMount(() => {
  if (lightingStore.zones.length > 0 && lightingStore.scenes.length === 0) {
    scenesSelected.value = false
  }

  showMenu.value = lightingStore.zones.length > 0 && lightingStore.scenes.length > 0
})

const onMenuSelected = (isScenes) => {
  scenesSelected.value = isScenes
}

const onLoadChanged = (controlId, sceneId, load) => {
  lightingStore.setLoadLevel(controlId, sceneId, load)
}

const onSceneChanged = (controlId, sceneId) => {
  lightingStore.setSelectedScene(controlId, sceneId)
  toast.info('Setting new scene...', {
        timeout: 8000
      })
}
</script>

<template>
  <div class="basic-lighting height-80vh flex flex-column align-center gap-20 pad-hv-0 fade-in"
    :class="{ 'align-center': !showMenu }">
    <div v-if="showMenu" class="lighting-menu flex gap-20 pad-bttom-10 width-75 justify-center align-center">
      <button class="lighting-menu-button pad-hv-20" style="width: 150px;" :class="scenesSelected ? 'bg-ok' : ''"
        @click="() => onMenuSelected(true)">
        Scenes
      </button>
      <button class="lighting-menu-button pad-hv-20" style="width: 150px;" :class="!scenesSelected ? 'bg-ok' : ''"
        @click="() => onMenuSelected(false)">
        Levels
      </button>
    </div>

    <div v-show="scenesSelected" class="flex flex-column align-center gap-20 controls width-100 pad-hv-0 fade-in"
      style="max-height: 75vh; overflow-y: scroll;">
      <LightingControlCard v-for="scene in lightingStore.scenes" :key="scene.Id" :lightingItem="scene" :is-zone="false"
        @setActive="onSceneChanged" />
    </div>

    <div v-show="!scenesSelected" class="flex flex-column align-center gap-20 controls width-100 pad-hv-0 fade-in"
      style="max-height: 75vh; overflow-y: scroll;">
      <LightingControlCard v-for="zone in lightingStore.zones" :key="zone.Id" :lightingItem="zone" :is-zone="true"
        @setLoad="onLoadChanged" />
    </div>
  </div>
</template>