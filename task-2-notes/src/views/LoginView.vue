<template>
  <div class="box login-box">
    <h1>Вход на сайт</h1>
    <hr class="divider" />

    <form @submit.prevent="login" class="form">
      <div class="field">
        <label for="username">Логин:</label>
        <input id="username" v-model="username" type="text" required />
      </div>

      <div class="field">
        <label for="password">Пароль:</label>
        <input id="password" v-model="password" type="password" required />
      </div>

      <button type="submit" class="btn-submit">Войти</button>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      username: '',
      password: ''
    }
  },
  methods: {
    login() {
      if (this.username.trim()) {
        localStorage.setItem('user', this.username)
        this.$emit('login-success')
        this.$router.push('/profile')
      }
    }
  }
}
</script>

<style scoped>
.login-box {
  max-width: 400px;
  margin: 0 auto;
  background-color: #ffffff;
  border: 1px solid #dcdcdc;
  border-radius: 4px;
  padding: 25px;
}

h1 {
  font-size: 22px;
  font-weight: normal;
}

.divider {
  border: none;
  border-top: 1px solid #eeeeee;
  margin: 15px 0;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

label {
  font-size: 14px;
  color: #333333;
}

input {
  padding: 8px 10px;
  border: 1px solid #cccccc;
  border-radius: 4px;
  font-size: 15px;
}

input:focus {
  outline: none;
  border-color: #0d6efd;
}

.btn-submit {
  background-color: #0d6efd;
  color: #ffffff;
  border: none;
  padding: 10px;
  border-radius: 4px;
  font-size: 15px;
  cursor: pointer;
}

.btn-submit:hover {
  background-color: #0b5ed7;
}
</style>
