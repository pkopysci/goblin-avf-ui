<script setup>
import { ref } from "vue"
import PortraitHeader from '@/components/PortraitHeader.vue'
import { useVideoStore } from '@/stores/videoStore'
import DiningItemListModal from '@/components/modals/dining/DiningItemListModal.vue'
import CardWrapper from "@/components/cards/CardWrapper.vue"
import TouchButton from "@/components/ui/TouchButton.vue"

const videoStore = useVideoStore()
const selectedIndex = ref(0)
const showList = ref(false)

const onMenuSelected = () => {
    showList.value = true;
}

const onMenuClosed =() => {
    showList.value = false;
}

const onItemSelected = (item) => {
    selectedIndex.value = videoStore.displays.indexOf(item);
    showList.value = false;
}

const onPowerChange = (setOn) => {
    videoStore.sendSingleDisplayPower(videoStore.displays[selectedIndex.value].Id, setOn)
}

const onChannelUp = () => {
    videoStore.sendChannelUp(videoStore.displays[selectedIndex.value].Id)
}

const onChannelDown = () => {
    videoStore.sendChannelDown(videoStore.displays[selectedIndex.value].Id)
}
</script>

<template>
    <DiningItemListModal
    v-show="showList"
    :title="'Select a Display'"
    :itemList="videoStore.displays"
    @on-close="onMenuClosed"
    @onItemSelect="onItemSelected($event)"/>

    <div class="flex flex-column flex-grow-1 fade-in">
        <PortraitHeader :selected-label="videoStore.displays[selectedIndex].Label" @on-menu-select="onMenuSelected" />
        <div class="flex flex-column flex-grow-1 gap-20 pad-hv-20" style="justify-content: space-evenly;">
            <CardWrapper class="flex flex-column align-center justify-content-center gap-20 pad-hv-20">
                <h2>Power</h2>
                <span class="flex gap-20">
                    <TouchButton
                    class="pad-hv-20"
                    style="width: 90px; height: 75px;"
                    @touched="onPowerChange(true)"
                    :is-active="videoStore.displays[selectedIndex].PowerState">
                        On
                    </TouchButton>
                    <TouchButton
                    class="pad-hv-20"
                    style="width: 90px; height: 75px;"
                    @touched="onPowerChange(false)"
                    :is-active="!videoStore.displays[selectedIndex].PowerState">
                        Off
                    </TouchButton>
                </span>
            </CardWrapper> 
            <CardWrapper class="flex flex-column align-center justify-content-center gap-20 pad-hv-20">
                <h2>Channel</h2>
                <span class="flex gap-20">
                    <TouchButton
                    class="pad-hv-20"
                    style="width: 90px; height: 75px;"
                    @touched="onChannelUp">
                        <i class="fa-solid fa-angle-up lg" />
                    </TouchButton>
                    <TouchButton
                    class="pad-hv-20"
                    style="width: 90px; height: 75px;"
                    @touched="onChannelDown">
                        <i class="fa-solid fa-angle-down lg"/>
                    </TouchButton>
                </span>
            </CardWrapper>
        </div>
    </div>
</template>