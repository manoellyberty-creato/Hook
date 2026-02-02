<script setup>
import { onMounted, onUnmounted, ref } from "vue";

const email = ref("");
const password = ref("");

const emit = defineEmits(['login'])

function onSubmit() {
  emit("login", {
    email: email.value,
    password: password.value,
  });
}

const props = defineProps({
  users: {
    type: Object,
    required: true,
  },
});

onMounted(() => {
  console.log("LoginForm component mounted", new Date());
});
console.log("test");
onUnmounted(() => {
  console.log("Login component mounted", new Date());
});
</script>

<template>
  <h2>LoginForm</h2>

  <div>
    <div>
      <form @submit.prevent="onSubmit">
        <div>
          <label for="email">Email:</label>
          <input type="email" id="email" name="email" v-model="email" />
        </div>
        <div>
          <label for="password">Password:</label>
          <input
            type="password"
            id="password"
            name="password"
            v-model="password"
          />
        </div>
        <button type="submit">Login</button>
      </form>
    </div>
  </div>
</template>

<style scoped></style>
