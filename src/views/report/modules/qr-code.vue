<template>
  <NCard class="card-wrapper">
    <NSpace justify="space-between">
      <NH1>
        <NText align-text type="primary">Title</NText>
      </NH1>

      <NH1>
        <NCountdown :duration="86400000"></NCountdown>
      </NH1>
    </NSpace>

    <NH4><NText type="error">Banner Description</NText></NH4>

    <NQrCode value="https://localhost:3000"></NQrCode>
  </NCard>
</template>
