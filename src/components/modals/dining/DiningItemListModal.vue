<script setup>
import TouchButton from '@/components/ui/TouchButton.vue';

defineProps(['title', 'itemList'])
const emit = defineEmits(['onClose', 'onItemSelect'])

const onCloseMenu = () =>
{
    emit('onClose')
}
const onItemSelected = (item) => {
    emit('onItemSelect', item)
}
</script>

<template>
    <div class="width-100vw height-100vh flex flex-column bg-surface-a0 fade-in notice"
        style="position:fixed; top:0; left: 0;">
        <div class="width-100 flex bg-surface-a10 gap-20 align-center" style="height: 70px;">
            <span class="flex-grow-1 pad-h-20" style="font-size: 1.6rem;">
                {{ title }}
            </span>
            <TouchButton class="height-100 pad-h-20 border-none" style="background: none;" @touched="onCloseMenu">
                <i class="fa-solid fa-xmark lg" />
            </TouchButton>
        </div>
        <div class="flex flex-column width-100" style="max-height: 570px; overflow-y: scroll;">
            <TouchButton class="border-none flex pad-hv-20" style="background: none; border-bottom: solid 1px var(--clr-surface-tonal-a10); border-radius: 0;"
                v-for="item in itemList" :key="item.Id" @touched="onItemSelected(item)">
                {{ item.Label }}
            </TouchButton>
        </div>
    </div>
</template>