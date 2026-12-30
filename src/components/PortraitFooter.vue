<script setup>
import { translateIconTag } from '@/data/translators'
import { useRootStore } from '@/stores/rootStore'
import { useModalStore } from '@/stores/modalStore'
import TouchButton from '@/components/ui/TouchButton.vue'

const rootStore = useRootStore()
const modalStore = useModalStore()

const onSelectPower = () => {
  modalStore.setShutdownConfirmationVisibility(true)
}
</script>

<template>
  <div class="flex border-none bg-nav justify-even width-100" style="height: 70px;">
    <router-link v-for="item in rootStore.menu" :key="item.Id"
      class="flex align-center pad-h-15 justify-center flex-grow-1 height-100" active-class="nav-active"
      :to="{ name: item.Control }">
      <i class="lg" :class="translateIconTag(item.Icon)"></i>
    </router-link>

    <TouchButton @touched="onSelectPower" class="border-none" style="background: none;flex-grow:1">
      <i class="fa-solid fa-power-off lg"></i>
    </TouchButton>
  </div>
</template>

<style scoped>
.nav-active {
  color: var(--clr-primary-a0);
  background-color: var(--clr-surface-a20);
}
</style>