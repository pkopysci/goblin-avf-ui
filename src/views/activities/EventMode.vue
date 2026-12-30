<script setup>
import { useCustomEventStore } from '@/stores/customEventStore'
import TouchButton from '@/components/ui/TouchButton.vue'
import { useToast } from 'vue-toastification'

const eventStore = useCustomEventStore()
const toast = useToast();

const onEventSelected = (eventId, eventLabel) => {
  eventStore.sendEventChange(eventId, true)
  toast.info(`Activating ${eventLabel}.`)
}
</script>
<template>
  <div
    class="fade-in flex align-center gap-20 flex-grow-1 flex-row justify-center pad-hv-20 flex-wrap"
  >
    <TouchButton
      v-for="event in eventStore.customEvents"
      :key="event.Id"
      class="flex align-center justify-center pad-hv-20 lg flex-wrap"
      :class="{ 'bg-ok': event.State }"
      style="width: 175px; height: 125px"
      @touched="onEventSelected(event.Id, event.Label)"
    >
      {{ event.Label }}
    </TouchButton>
  </div>
</template>
