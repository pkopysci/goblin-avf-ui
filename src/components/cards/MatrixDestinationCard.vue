<script setup>
import CardWrapper from './CardWrapper.vue';

defineProps(['title'])
</script>

<template>
    <CardWrapper class="flex flex-column" style="min-height:280px; width: 250px">
        <div class="flex align-center justify-center pad-top-15">
            <h2 class="lg strong">{{ title }}</h2>
        </div>
        <div class="flex flex-column flex-grow-1">
            <slot></slot>
        </div>
    </CardWrapper>
</template>