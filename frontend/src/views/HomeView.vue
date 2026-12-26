<script setup lang="ts">
import { onMounted, ref } from 'vue'

const status = ref('Checking...')

onMounted(async () => {
  try {
    const response = await fetch('/api/health')
    if (!response.ok) throw new Error()
    const data: { status: string } = await response.json()
    status.value = data.status === 'ok' ? 'Online' : 'Offline'
  } catch {
    status.value = 'Offline'
  }
})
</script>

<template>
  <main>
    <h1>RentBridge</h1>
    <p>Clear rental costs and direct chat for tenants and landlords.</p>
    <p>Server: <strong>{{ status }}</strong></p>
  </main>
</template>