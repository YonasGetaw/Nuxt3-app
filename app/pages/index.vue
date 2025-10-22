<template>
  <div class="min-h-screen flex flex-col items-center justify-center bg-gradient-to-br from-blue-100 via-white to-purple-100">
    <div class="bg-white p-10 rounded-3xl shadow-2xl w-full max-w-md text-center border border-gray-100">
      <h1 class="text-4xl font-extrabold text-gray-800 mb-8">
        Welcome to <span class="text-blue-600">NuxtAuth</span> 🚀
      </h1>

      <p class="text-gray-500 mb-10 text-sm">
        Please choose an option to continue
      </p>

      <div class="flex flex-col gap-4">
        <NuxtLink
          to="/login"
          class="w-full bg-blue-600 text-white py-3 rounded-xl font-semibold hover:bg-blue-700 transition"
        >
          Login
        </NuxtLink>

        <NuxtLink
          to="/register"
          class="w-full bg-purple-600 text-white py-3 rounded-xl font-semibold hover:bg-purple-700 transition"
        >
          Register
        </NuxtLink>
      </div>
    </div>
  </div>
</template>
