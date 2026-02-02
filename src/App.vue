<script setup>
import LoginForm from "./components/LoginForm.vue";
import UserDashboard from "./components/UserDashboard.vue";
import { ref } from "vue";

const users = ref([
  {
    id: 1,
    email: "alice@test.com",
    password: "1234",
    name: "Alice",
    stats: {
      loginAt: null,
      logoutAt: null,
      clicks: 0,
    },
  },
  {
    id: 2,
    email: "antoine@test.com",
    password: "1234",
    name: "Antoine",
    stats: {
      loginAt: null,
      logoutAt: null,
      clicks: 0,
    },
  },
]);

const currentUser = ref(null);

function connexion(event) {
  console.log("Login event received", event);

  const user = users.value.find(
    (u) => u.email === event.email && u.password === event.password,
  );

  console.log("Found user", event);

  if (user) {
    user.stats.loginAt = new Date();
    user.stats.logoutAt = null;
    user.stats.clicks = 0;
    currentUser.value = user;
    console.log('User logged in', currentUser.value);
  }else{
    console.log('Invalid credentials');
  }
}
</script>

<template>
  <div>
    <h1>Welcome to the App</h1>
    <LoginForm @login="connexion" v-if="!currentUser" :users="users[0]" />
    <UserDashboard v-else />
  </div>
</template>

<style scoped></style>
