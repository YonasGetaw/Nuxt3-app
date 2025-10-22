<script setup>
import { reactive } from 'vue'
import useVuelidate from '@vuelidate/core'
import { required, email, minLength } from '@vuelidate/validators'

// form data
const form = reactive({
  name: '',
  email: '',
  username: '',
  password: ''
})

// validation rules
const rules = {
  name: { required },
  email: { required, email },
  username: { required, minLength: minLength(3) },
  password: { required, minLength: minLength(6) }
}

const v$ = useVuelidate(rules, form)

// handle submit
function submitForm() {
  v$.value.$touch()
  if (!v$.value.$invalid) {
    // Save user in localStorage for now
    const users = JSON.parse(localStorage.getItem('users') || '[]')
    users.push({ ...form })
    localStorage.setItem('users', JSON.stringify(users))
    alert('🎉 Registration successful!')
    form.name = ''
    form.email = ''
    form.username = ''
    form.password = ''
  }
}
</script>

<template>
  <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-purple-50 to-pink-100">
    <div class="bg-white shadow-xl rounded-2xl p-8 w-full max-w-md">
      <h2 class="text-3xl font-bold text-center text-gray-800 mb-6">Register 🚀</h2>

      <form @submit.prevent="submitForm" class="flex flex-col gap-4">
        <!-- Name -->
        <input v-model="form.name" type="text" placeholder="Full Name"
          class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-purple-400 outline-none"/>
        <span v-if="v$.name.$error" class="text-red-500 text-sm">Name is required</span>

        <!-- Email -->
        <input v-model="form.email" type="email" placeholder="Email"
          class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-purple-400 outline-none"/>
        <span v-if="v$.email.$error" class="text-red-500 text-sm">Invalid email</span>

        <!-- Username -->
        <input v-model="form.username" type="text" placeholder="Username"
          class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-purple-400 outline-none"/>
        <span v-if="v$.username.$error" class="text-red-500 text-sm">
          Username required (min 3 chars)
        </span>

        <!-- Password -->
        <input v-model="form.password" type="password" placeholder="Password"
          class="w-full px-4 py-2 border rounded-lg focus:ring-2 focus:ring-purple-400 outline-none"/>
        <span v-if="v$.password.$error" class="text-red-500 text-sm">Password min 6 chars</span>

        <button type="submit"
          class="w-full bg-purple-600 text-white py-2 rounded-lg hover:bg-purple-700 transition">
          Register
        </button>
      </form>

      <p class="mt-6 text-center text-sm">
        Already have an account?
        <NuxtLink to="/login" class="text-purple-600 hover:underline">Login</NuxtLink>
      </p>
    </div>
  </div>
</template>
