<script setup lang="ts">
import { ref } from 'vue';

const selectedCategory = ref(['fiction', 'non-fiction']);
</script>

<template>
  <NCard class="card-wrapper">
    <NSpace justify="space-between">
      <NStatistic label="User Online">10</NStatistic>
      <NStatistic label="User Subscribed">
        <NNumberAnimation :from="0" :to="100000" />
      </NStatistic>
    </NSpace>

    <NFlex class="mt-[10px]" vertical size="small">
      <NText type="warning">Selected Category:</NText>
      <NDynamicTags v-model:value="selectedCategory" class="mt-[10px]" />
    </NFlex>
  </NCard>
</template>
