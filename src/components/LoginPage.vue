<template>
  <div class="login-container">
    <h2>Авторизація</h2>
    <form @submit.prevent="login">
      <input v-model="username" type="text" placeholder="Логін" autocomplete="username">
      <input v-model="password" type="password" placeholder="Пароль" autocomplete="current-password">
      <button type="submit" :disabled="loading">Увійти</button>
    </form>
    <p v-if="message" class="error">{{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      username: '',
      password: '',
      message: '',
      loading: true,
      users: [],
    };
  },
  async mounted() {
    try {
      const response = await fetch('/admin.json');
      if (!response.ok) {
        throw new Error(`HTTP помилка: ${response.status}`);
      }
      this.users = await response.json();
    } catch (error) {
      console.error(`Помилка завантаження JSON: ${error}`);
      this.message = 'Помилка сервера! Спробуйте пізніше.';
    } finally {
      this.loading = false;
    }
  },
  methods: {
    login() {
      if (!this.username.trim() || !this.password) {
        this.message = 'Введіть логін та пароль!';
        return;
      }

      const user = this.users.find((u) =>
        u.username === this.username.trim() && u.password === this.password
      );

      if (user) {
        localStorage.setItem('authUser', user.username);
        this.message = '';
        this.$router.push('/profile');
      } else {
        this.message = 'Невірний логін або пароль!';
      }
    },
  },
};
</script>

<style scoped>
.login-container {
  width: min(400px, calc(100% - 32px));
  margin: 50px auto;
  text-align: center;
}

form {
  display: grid;
  gap: 12px;
}

input,
button {
  width: 100%;
  padding: 11px 12px;
}

.error {
  color: #b91c1c;
}
</style>