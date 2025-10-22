<script setup>
import { reactive } from 'vue'
import useVuelidate from '@vuelidate/core'
import { required, minLength } from '@vuelidate/validators'

const form = reactive({
  emailOrUsername: '',
  password: ''
})

const rules = {
  emailOrUsername: { required },
  password: { required, minLength: minLength(6) }
}

const v$ = useVuelidate(rules, form)

function submitForm() {
  v$.value.$touch()
  if (!v$.value.$invalid) {
    const users = JSON.parse(localStorage.getItem('users') || '[]')
    const user = users.find(
      u => (u.email === form.emailOrUsername || u.username === form.emailOrUsername) &&
           u.password === form.password
    )

    if (user) {
      alert(`✅ Welcome back, ${user.name}!`)
      form.emailOrUsername = ''
      form.password = ''
    } else {
      alert('❌ Invalid credentials')
    }
  }
}
</script>

<template>
  <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-blue-50 to-purple-100">
    <div class="bg-white shadow-xl rounded-2xl p-8 w-full max-w-md">
      <h2 class="text-3xl font-bold text-center text-gray-800 mb-6">Login 👋</h2>

      <form @submit.prevent="submitForm" class="flex flex-col gap-4">
        <!-- Email or Username -->
        <input v-model="form.emailOrUsername" type="text" placeholder="Email or Username"
          class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-400 outline-none"/>
        <span v-if="v$.emailOrUsername.$error" class="text-red-500 text-sm">Required</span>

        <!-- Password -->
        <input v-model="form.password" type="password" placeholder="Password"
          class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-400 outline-none"/>
        <span v-if="v$.password.$error" class="text-red-500 text-sm">Password min 6 chars</span>

        <button type="submit"
          class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition">
          Login
        </button>
      </form>

      <p class="mt-6 text-center text-sm">
        Don’t have an account?
        <NuxtLink to="/register" class="text-blue-600 hover:underline">Register</NuxtLink>
      </p>
    </div>
  </div>
</template>
