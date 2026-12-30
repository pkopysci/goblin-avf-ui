<script setup>
import { translateIconTag } from '@/data/translators';
import TouchButton from './TouchButton.vue';

defineProps(['id','label','icon', 'isActive'])
defineEmits(['onSelect'])
</script>

<template>
    <TouchButton class="source-button" :class="{'bg-ok': isActive}" @touched="$emit('onSelect', id)">
        <i v-if="icon" :class="translateIconTag(icon)"></i>
        {{ label }}
    </TouchButton>
</template>