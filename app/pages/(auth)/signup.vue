<template>
  <div>
    <form autocomplete="off" class="flex flex-col gap-2.5">
      <h1 class="font-bold text-2xl">Sign Up</h1>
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
      <button class="bg-lime-800 text-white p-2 text-sm">Sign Up</button>
      <NuxtLink to="/signin" class="text-sm underline text-center"
        >Sign in</NuxtLink
      >
    </form>
  </div>
</template>
