<script setup>
import { translateIconTag } from '@/data/translators'
import { useRootStore } from '@/stores/rootStore'

const rootStore = useRootStore()

</script>
<template>
  <nav class="flex flex-column bg-nav">
    <ul class="flex flex-column height-100" style="max-width: 100%; overflow-y: scroll;">
      <li v-for="item in rootStore.menu" :key="item.Id">

        <router-link class="flex align-center justify-left gap-15 lg pad-left-20" style="text-wrap: wrap; min-height: 95px;"
          active-class="nav-active" :to="{ name: item.Control }">
          <i class="flex align-center justify-center" :class="translateIconTag(item.Icon)"></i>
          {{ item.Label }}
        </router-link>

      </li>
    </ul>
  </nav>
</template>

<style scoped>
.nav-active {
  color: var(--clr-primary-a0);
  background-color: var(--clr-surface-a20);
} 
</style>
