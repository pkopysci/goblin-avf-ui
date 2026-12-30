<script setup>
import { ref, onMounted, computed } from 'vue'
import { RouterView } from 'vue-router'
import { useModalStore } from '@/stores/modalStore'
import { useRootStore } from '@/stores/rootStore'
import { useSecurityStore } from '@/stores/securityStore'
import { emptyChannel, useAudioStore } from '@/stores/audioStore'
import { useCustomEventStore } from '@/stores/customEventStore'
import MainNav from '@/components/ui/MainNav.vue'
import SystemInfoModal from '@/components/modals/SystemInfoModal.vue'
import SystemErrorsModal from '@/components/modals/SystemErrorsModal.vue'
import ConfirmationModal from '@/components/modals/ConfirmationModal.vue'
import TransportsModal from '@/components/modals/transports/TransportsModal.vue'
import ActiveHeader from '@/components/ui/ActiveHeader.vue'
import LoadingModal from '@/components/modals/LoadingModal.vue'
import AudioChannelModal from '@/components/modals/AudioChannelModal.vue'
import ActiveFooter from '@/components/ActiveFooter.vue'
import PortraitFooter from '@/components/PortraitFooter.vue'
import router from '@/router'

const modalStore = useModalStore()
const rootStore = useRootStore()
const audioStore = useAudioStore()
const customEventStore = useCustomEventStore()
const securityStore = useSecurityStore()
const loading = ref(true)

const theaterEvent = computed(() => customEventStore.getCustomEvent('theater'))
const pgmAudioChannel = computed(() => {
  if (theaterEvent.value?.State) {
    return audioStore.outputs.find(ch => ch.Tags.includes('theater')) ?? emptyChannel
  }
  return audioStore.programAudio ?? emptyChannel
})

onMounted(() => {
  setTimeout(() => {
    loading.value = false
  }, 10000)
  router.push({name: rootStore.defaultActivity})
})

const onShutdownConfirm = () => {
  modalStore.setShutdownConfirmationVisibility(false)
  rootStore.requestUseStateChange(false)
}

const onShutdownCancel = () => {
  modalStore.setShutdownConfirmationVisibility(false)
}
</script>

<template>
  <Transition>
    <LoadingModal :text="'Starting up...'" v-show="loading" />
  </Transition>
  <ConfirmationModal v-show="modalStore.shutdownConfirmationVisible" title="End this session?"
    message="This will turn off the system and enter standby mode." confirmText="End Session" cancelText="Cancel"
    @confirm="onShutdownConfirm" @cancel="onShutdownCancel" />

  <SystemInfoModal v-show="modalStore.helpVisible" />
  <SystemErrorsModal v-show="modalStore.errorListVisible" />
  <TransportsModal v-if="modalStore.sourceControlState.isVisible" />
  <AudioChannelModal v-show="modalStore.pgmAudioVisible" width="40vw" :showCloseButton="true"
    :audioChannel="pgmAudioChannel"
    @closeModal="modalStore.setProgramAudioVisibility(false)" />

<!-- Landscape mode UI -->
  <div v-if="!rootStore.isPortrait" class="active-view" @click="securityStore.resetTimer">
    <MainNav />
    <section class="flex flex-column" style="max-height: 100vh;">
      <ActiveHeader />
      <RouterView></RouterView>
      <ActiveFooter v-if="!audioStore.showHeaderAudio && audioStore.programAudio" />
    </section>
  </div>

  <!-- Portrait mode UI -->
  <div v-else class="active-view-portrait flex flex-column" @click="securityStore.resetTimer">
    <RouterView></RouterView>
    <PortraitFooter />
  </div>
</template>

<style scoped>
.active-view {
  display: grid;
  grid-template-columns: 16% auto;
  height: 100vh;
  width: 100vw;
}

.active-view-portrait {
  height: 100vh;
  width: 100vw;
  max-height: 640px;
  max-width: 360px;
}
</style>