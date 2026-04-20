<template>
  <div>
    <form autocomplete="off" class="flex flex-col gap-2.5">
      <h1 class="font-bold text-2xl">Sign In</h1>
      <input
        type="email"
        autocomplete="off"
        class="p-2 w-60"
        placeholder="Email"
      />
      <input
        type="password"
        autocomplete="new-password"
        class="p-2 w-60"
        placeholder="Password"
      />
      <button class="bg-lime-800 text-white p-2 text-sm">Sign In</button>
      <NuxtLink to="/signup" class="text-sm underline text-center"
        >Sign Up</NuxtLink
      >
    </form>
  </div>
</template>

<script setup lang="ts">
definePageMeta({});
</script>
