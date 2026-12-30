<script setup>
import { useControlledDeviceStore } from '@/stores/controlledDeviceStore';
import { irCommands } from '@/data/irCommands';
import NavPad from '@/components/ui/NavPad.vue';
import CardWrapper from '@/components/cards/CardWrapper.vue';

const props = defineProps({
    device: {
        type: Object,
        required: true,
    }
})

const devControlStore = useControlledDeviceStore()

const onTransportSelect = (transport) =>  {
    let cmd = irCommands.get(transport)
    console.log(cmd)
    devControlStore.sendDeviceTransportCommand(props.device.Id, cmd)
}
</script>

<template>
    <div class="flex flex-column flex-grow-1 gap-20">
        <div class="flex flex-grow-1 align-center justify-space-around">
            <NavPad
            center-label="Select"
            @upPressed="onTransportSelect('up')"
            @downPressed="onTransportSelect('down')"
            @leftPressed="onTransportSelect('left')"
            @rightPressed="onTransportSelect('right')"
            @centerPressed="onTransportSelect('select')"/>

            <div class="flex flex-column gap-40 justify-center">
                <div class="flex gap-20 justify-center" v-if="device.SupportsColors" >
                    <button class="color-buttons-button" @click="onTransportSelect('red')" style="background-color: red"></button>
                    <button class="color-buttons-button" @click="onTransportSelect('green')" style="background-color: green"></button>
                    <button class="color-buttons-button" @click="onTransportSelect('blue')" style="background-color: blue"></button>
                    <button class="color-buttons-button" @click="onTransportSelect('yellow')" style="background-color: yellow"></button>
                </div>
                <div class="flex gap-40 justify-center">
                    <button v-if="device.SupportsDigitalCableControl" class="bluray-button" @click="onTransportSelect('menu')">Menu</button>
                    <button class="bluray-button" @click="onTransportSelect('back')">Return</button>
                </div>
                <div class="flex gap-40 justify-center">
                    <button class="bluray-button" @click="onTransportSelect('guide')">Popup</button>
                    <button class="bluray-button" @click="onTransportSelect('exit')">Home</button>
                </div>
            </div>
        </div>

        <CardWrapper class="footer-buttons flex justify-space-between gap-20 pad-hv-20 align-center">
            <!-- <button class="remote-button" @click="onTransportSelect('powerOn')">Power On</button>
            <button class="remote-button" @click="onTransportSelect('powerOff')">Power Off</button> -->
            <button class="remote-button" @click="onTransportSelect('skipBack')"><i class="fa-solid fa-step-backward" /></button>
            <button class="remote-button" @click="onTransportSelect('scanBack')"><i class="fa-solid fa-backward" /></button>

            <button class="bluray-button" @click="onTransportSelect('play')"><i class="fa-solid fa-play" /></button>
            <button class="bluray-button" @click="onTransportSelect('pause')"><i class="fa-solid fa-pause" /></button>
            
            <button class="remote-button" @click="onTransportSelect('stop')"><i class="fa-solid fa-stop" /></button>
            <button class="remote-button" @click="onTransportSelect('scanFwd')"><i class="fa-solid fa-forward" /></button>
            <button class="remote-button" @click="onTransportSelect('skipFwd')"><i class="fa-solid fa-step-forward" /></button>
        </CardWrapper>
    </div>
</template>

<style scoped>
.bluray-button {
    width: 125px;
    height: 125px;}
</style>