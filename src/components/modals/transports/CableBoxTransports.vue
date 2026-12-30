<script setup>
import { ref, onBeforeUnmount } from 'vue'
import { useControlledDeviceStore } from '@/stores/controlledDeviceStore'
import { irCommands } from '@/data/irCommands'
import ItemListCard from '@/components/cards/ItemListCard.vue'
import CardWrapper from '@/components/cards/CardWrapper.vue'
import NavPad from '@/components/ui/NavPad.vue'
import UpDownButtonColumn from '@/components/ui/UpDownButtonColumn.vue'
import KeypadModal from '@/components/modals/transports/KeypadModal.vue'
import DvrModal from './DvrModal.vue'

const props = defineProps({
    device: {
        type: Object,
        required: true,
    }
})

const devControlStore = useControlledDeviceStore()

const showKeypad = ref(false)
const showDvrModal = ref(false)

onBeforeUnmount(() => {
    showKeypad.value = false
    showDvrModal.value = false
})

const onSendTransport = (transport) => {
    devControlStore.sendDeviceTransportCommand(props.device.Id, transport)
}

const onSendFavorite = (favId) => {
    devControlStore.sendDeviceFavoriteCommand(props.device.Id, favId)
}

const setKeypadState = (state) => {
    showKeypad.value = state
}

const setDvrState = (state) => {
    showDvrModal.value = state
}
</script>

<template>
<KeypadModal :device-id="device.Id" v-show="showKeypad" @on-close="() => setKeypadState(false)"></KeypadModal>

<DvrModal :device-id="device.Id" :is-dvr="device.SupportsRecord" v-if="showDvrModal"
@on-close="() => setDvrState(false)"></DvrModal>

<div class="transports-content flex flex-grow-1 align-center justify-center" :class="device.SupportsDigitalCableControl ? '' : 'gap-20'">
    <ItemListCard v-if="device.Favorites.length > 0" @onSelect="onSendFavorite" style="max-width: 200px" :items="device.Favorites" />

    <section v-if="device.SupportsDigitalCableControl" class="remote-controls flex flex-column align-space-between height-100 pad-left-20 flex-grow-1 gap-20">
        <div class="remote-main flex justify-space-between flex-grow-1">
            <CardWrapper v-if="device.SupportsChannelControl" style="padding: 20px; display: flex; gap: 20px">
            <UpDownButtonColumn
                @topButtonPresssed="() => setKeypadState(true)"
                topButtonText="Keypad"
                @setKeypadState="setKeypadState(true)"
                @upPressed="onSendTransport(irCommands.get('chanUp'))"
                @downPressed="onSendTransport(irCommands.get('chanDown'))"
                buttonsLabel="Channel" />

            <UpDownButtonColumn
                @topButtonPresssed="onSendTransport(irCommands.get('Guide'))"
                @upPressed="onSendTransport(irCommands.get('pageUp'))"
                @downPressed="onSendTransport(irCommands.get('pageDown'))"
                topButtonText="Guide"
                buttonsLabel="Page"
             />
            </CardWrapper>

            <NavPad
            @upPressed="onSendTransport(irCommands.get('up'))"
            @downPressed="onSendTransport(irCommands.get('down'))"
            @leftPressed="onSendTransport(irCommands.get('left'))"
            @rightPressed="onSendTransport(irCommands.get('right'))"
            @centerPressed="onSendTransport(irCommands.get('select'))"
            center-label="Select" />

            <CardWrapper class="button-column flex flex-column align-center justify-space-between gap-10 pad-hv-20">
            <button class="remote-button" @click="onSendTransport(irCommands.get('exit'))">Exit</button>
            <button class="remote-button" @click="onSendTransport(irCommands.get('guide'))">Guide</button>
            <button class="remote-button" @click="onSendTransport(irCommands.get('menu'))">Menu</button>
            <button class="remote-button" @click="onSendTransport(irCommands.get('previous'))">Prev.</button>
            </CardWrapper>
        </div>

        <CardWrapper class="footer-buttons"
            style="display: flex; padding: 20px; align-items: center; justify-content: space-between">
            <div style="display: flex; gap: 20px">
                <button class="remote-button" v-if="device.SupportsDiscretePower"
                    @click="onSendTransport(irCommands.get('powerOn'))">
                    Power On
                </button>

                <button class="remote-button" v-if="device.SupportsDiscretePower"
                    @click="onSendTransport(irCommands.get('powerOff'))">
                    Power Off
                </button>

                <button class="remote-button" v-else @click="onSendTransport(irCommands.get('powerToggle'))">Power</button>
            </div>

            <button class="remote-button" v-if="device.SupportsPlaybackControl"
            @click="() => setDvrState(true)">
            DVR
            </button>

            <div v-if="device.SupportsColors" class="color-buttons flex gap-20">
                <button class="color-buttons-button" @click="onSendTransport(irCommands.get('red'))" style="background-color: red"></button>
                <button class="color-buttons-button" @click="onSendTransport(irCommands.get('green'))" style="background-color: green"></button>
                <button class="color-buttons-button" @click="onSendTransport(irCommands.get('blue'))" style="background-color: blue"></button>
                <button class="color-buttons-button" @click="onSendTransport(irCommands.get('yellow'))" style="background-color: yellow"></button>
            </div>
        </CardWrapper>
    </section>

    <CardWrapper v-else  style="padding: 20px; display: flex; gap: 20px; height: 94%; ">
        <UpDownButtonColumn v-if="device.SupportsChannelControl"
            @topButtonPresssed="() => setKeypadState(true)"
            topButtonText="Keypad"
            @setKeypadState="setKeypadState(true)"
            @upPressed="onSendTransport(irCommands.get('chanUp'))"
            @downPressed="onSendTransport(irCommands.get('chanDown'))"
            buttonsLabel="Channel" />
    </CardWrapper>
</div>
</template>