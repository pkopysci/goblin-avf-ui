<script setup>
import { ref, onBeforeMount, onBeforeUnmount } from 'vue'
import { useModalStore } from '@/stores/modalStore'
import { useControlledDeviceStore, emptyDevice, CTV_TAG, BLURAY_TAG } from '@/stores/controlledDeviceStore'
import ModalWrapper from '../ModalWrapper.vue'
import CableBoxTransports from './CableBoxTransports.vue'
import BlurayTransports from './BlurayTransports.vue'

const modalStore = useModalStore()
const devControlStore = useControlledDeviceStore()
const device = ref(emptyDevice)
const showKeypad = ref(false)
const showDvrModal = ref(false)

onBeforeMount(() => {
  let found = devControlStore.devices.find((x) => x.Id === modalStore.sourceControlState.id)
  device.value = found ? found : emptyDevice
})

onBeforeUnmount(() => {
  showKeypad.value = false
  showDvrModal.value = false
})

</script>

<template>
  <ModalWrapper level="notice" :style="{ padding: '20px', display: 'flex', flexDirection: 'column', height: '90vh' }">
    <div class="transport-header flex align-center justify-space-between margin-bottom-10">
      <h1>{{ device.Label }}</h1>
      <button class="pad-hv-20" @click="modalStore.setSourceControlState(device.Id, false)">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <CableBoxTransports v-if="device.Tags.includes(CTV_TAG)" :device="device" />
    <BlurayTransports v-if="device.Tags.includes(BLURAY_TAG)" :device="device" />
  </ModalWrapper>
</template>