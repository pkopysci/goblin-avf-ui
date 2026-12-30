<script setup>
import { translateIconTag } from '@/data/translators'
import { useModalStore } from '@/stores/modalStore'
import ItemListModalWrapper from './ItemListModalWrapper.vue'
import { computed } from 'vue'

const props = defineProps({
  sourceList: {
    type: Array,
    required: true
  },
  destinationId: {
    type: String,
    default: ''
  },
  selectedId: {
    type: String,
    default: ''
  },
  title: {
    type: String,
    default: 'Select a Source'
  }
})

const emit = defineEmits(['onSourceSelect'])
const modalStore = useModalStore()
const currentSourceId = computed(() => props.selectedId)
const currentTitle = computed(() => props.title)

const onModalClose = () => {
  modalStore.setSourceListVisibility(false)
}

const SourceSelected = (id) => {
  emit('onSourceSelect', id, props.destinationId)
  onModalClose()
}
</script>

<template>
  <ItemListModalWrapper @closeModal="onModalClose" :title="currentTitle">
    <button
      v-for="source in sourceList"
      :key="source.Id"
      :id="source.Id"
      class="flex justify-left gap-30 square pad-hv-30 width-100 border-none border-bottom lg bg-surface-a0"
      :class="{ 'bg-ok': source.Id == currentSourceId }"
      @click="
        () => {
          SourceSelected(source.Id)
        }
      "
    >
      <i class="lg" :class="translateIconTag(source.Icon)"></i>
      {{ source.Label }}
    </button>
  </ItemListModalWrapper>
</template>