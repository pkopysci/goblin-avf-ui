<script setup>
import TouchButton from './ui/TouchButton.vue';
const props = defineProps(['selectedLabel'])
const emit = defineEmits(['onMenuSelect'])

const menuSelected = () => emit('onMenuSelect')

</script>

<template>
    <div class="flex width-full border-none bg-nav align-center" style="height:70px;">
        <span class="flex-grow-1 pad-h-20 lg">{{ props.selectedLabel }}</span>
        <TouchButton @touched="menuSelected" class="border-none pad-h-20 height-100" style="background: none">
            <i class="fa-solid fa-bars lg" />
        </TouchButton>
    </div>
</template>