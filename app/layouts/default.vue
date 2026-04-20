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
</script>

<template>
  <nav>
    <ul class="flex border-b">
      <li v-for="link in links">
        <NuxtLink :to="link.path" :key="link.path" v-slot="{ isActive }">
          <span
            :class="[
              'block px-4 py-2 bg-green-50 text-sm transition-colors hover:bg-green-100',
              {
                'bg-green-500 text-white  hover:bg-green-500': isActive,
              },
            ]"
          >
            {{ link.name }}
          </span>
        </NuxtLink>
      </li>
    </ul>
  </nav>
  <slot />
</template>
