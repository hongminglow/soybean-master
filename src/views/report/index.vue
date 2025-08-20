<script setup lang="ts">
import DataTable from './modules/data-table.vue';
import QrCode from './modules/qr-code.vue';
import ReportStatistics from './modules/report-statistics.vue';
</script>

<template>
  <NGrid cols="2" x-gap="8">
    <NGi>
      <QrCode />
    </NGi>
    <NGi>
      <ReportStatistics />
    </NGi>
    <NGi span="2">
      <DataTable />
    </NGi>
  </NGrid>
</template>
