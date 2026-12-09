<script setup lang="ts">
import { useDark } from '@vueuse/core';
import NotificationContainer from './components/NotificationContainer.vue';

useDark();
</script>

<template>
  <RouterView />
  <NotificationContainer />
</template>

<style scoped></style>
