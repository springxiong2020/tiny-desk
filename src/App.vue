<script setup lang="ts">
import AppLayout from "./components/layout/AppLayout.vue";
</script>

<template>
  <AppLayout>
    <RouterView v-slot="{ Component }">
      <KeepAlive exclude="SitesManagePage">
        <component :is="Component" />
      </KeepAlive>
    </RouterView>
  </AppLayout>
</template>
