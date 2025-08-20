<script setup lang="ts">
import { ref } from 'vue';

interface TTableItem {
  id: number;
  title: string;
  description: string;
  date: string;
  status: string;
}

const sampleData = ref<TTableItem[]>([
  {
    id: 1,
    title: 'Title 1',
    description: 'Description 1',
    date: 'Date 1',
    status: 'Status 1'
  },
  {
    id: 2,
    title: 'Title 2',
    description: 'Description 2',
    date: 'Date 2',
    status: 'Status 2'
  },
  {
    id: 3,
    title: 'Title 3',
    description: 'Description 3',
    date: 'Date 3',
    status: 'Status 3'
  }
]);
</script>

<template>
  <NCard class="card-wrapper">
    <NTable size="small">
      <NThead>
        <NTr>
          <NTh>No</NTh>
          <NTh>Title</NTh>
          <NTh>Description</NTh>
          <NTh>Date</NTh>
          <NTh>Status</NTh>
        </NTr>
      </NThead>

      <NTbody v-for="item in sampleData" :key="item.id">
        <NTr>
          <NTd>{{ item.id }}</NTd>
          <NTd>{{ item.title }}</NTd>
          <NTd>{{ item.description }}</NTd>
          <NTd>{{ item.date }}</NTd>
          <NTd>{{ item.status }}</NTd>
        </NTr>
      </NTbody>
    </NTable>
  </NCard>
</template>
