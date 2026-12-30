<script setup>
import { translateIconTag } from '@/data/translators'
import ListButton from '../ui/ListButton.vue'
import CardWrapper from './CardWrapper.vue'
defineProps(['items'])
defineEmits(['onSelect'])
</script>
<template>
  <CardWrapper style="height: 100%">
    <ul class="flex flex-column">
      <li v-for="item in items" :key="item.Id">
        <ListButton
        style="width:100%"
        @click="$emit('onSelect', item.Id)">
          <i v-if="item.Icon" :class="translateIconTag(item.Icon)"></i>
          <span class="text-right">{{ item.Label }}</span>
        </ListButton>
      </li>
    </ul>
  </CardWrapper>
</template>
