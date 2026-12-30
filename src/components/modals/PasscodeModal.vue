<script setup>
import { useSecurityStore } from '@/stores/securityStore'
import NumberPad from '../ui/NumberPad.vue'
import ModalWrapper from './ModalWrapper.vue'

const securityStore = useSecurityStore()

const onKeypadyEnter = (code) => {
  securityStore.validatePasscode(code)
}
</script>

<template>
  <ModalWrapper level="notice">
    <div class="flex flex-column justify-center align-center gap-10 height-75vh pad-hv-20">
      <h1>Enter Passcode to Unlock</h1>
      <NumberPad
        :show-enter="true"
        :show-entry-field="true"
        :is-passcode="true"
        @enterWithEntrySelected="onKeypadyEnter"
      ></NumberPad>
    </div>
  </ModalWrapper>
</template>
