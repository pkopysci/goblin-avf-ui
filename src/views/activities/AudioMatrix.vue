<script setup>
import { useAudioStore } from '@/stores/audioStore';
import { useModalStore } from '@/stores/modalStore';
import AudioDestinationCard from '@/components/cards/AudioDestinationCard.vue';
import AudioDestinationModal from '@/components/modals/AudioDestinationModal.vue';

const audioStore = useAudioStore();
const modalStore = useModalStore();

const onDestinationSelected = (id) => {
    modalStore.setAudioDestinationControlState(id, true);
}

</script>

<template>
    <AudioDestinationModal v-show="modalStore.audioDestinationControlState.isVisible" />

    <div class="fade-in flex align-center gap-20 flex-grow-1 flex-row justify-center pad-hv-20 flex-wrap"
        style="max-height: 75vh; overflow-y: scroll;">
        <AudioDestinationCard v-for="dest in audioStore.outputs" :key="dest.Id" :dataObject="dest"
            @control-selected="onDestinationSelected" />
    </div>
</template>