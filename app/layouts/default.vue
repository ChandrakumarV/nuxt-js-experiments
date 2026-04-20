<script setup lang="ts">
const links = [
  {
    name: "Home",
    path: "/",
  },
  {
    name: "About",
    path: "/about",
  },
];

const props = defineProps<{
  title?: string;
}>();
</script>

<template>
  <BaseNav />
  <h1 v-if="title" class="font-bold text-xl">{{ title }}</h1>

  <slot />
</template>
