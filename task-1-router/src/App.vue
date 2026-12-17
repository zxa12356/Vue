<template>
  <div class="layout">
    <header class="header">
      <div class="container header-inner">
        <a class="logo" @click.prevent="goHome" href="/">MyVueApp</a>

        <nav class="nav">
          <router-link to="/" exact-active-class="active">Главная</router-link>
          <router-link v-if="!isAuth" to="/login">Вход</router-link>
          <router-link v-if="isAuth" to="/profile">Профиль</router-link>
          <button v-if="isAuth" @click="logout" class="btn-logout">Выйти</button>
        </nav>
      </div>
    </header>

    <main class="container main">
      <router-view @login-success="handleLogin" />
    </main>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isAuth: Boolean(localStorage.getItem('user'))
    }
  },
  methods: {
    goHome() {
      this.$router.push('/')
    },
    handleLogin() {
      this.isAuth = true
    },
    logout() {
      localStorage.removeItem('user')
      this.isAuth = false
      this.$router.push('/login')
    }
  }
}
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Arial, Helvetica, sans-serif;
  background-color: #f2f3f5;
  color: #222222;
  font-size: 15px;
  line-height: 1.5;
}

.container {
  max-width: 960px;
  margin: 0 auto;
  padding: 0 20px;
}

.header {
  background-color: #2b3035;
  color: #ffffff;
  border-bottom: 1px solid #1d2124;
}

.header-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 56px;
}

.logo {
  color: #ffffff;
  text-decoration: none;
  font-size: 19px;
  font-weight: bold;
}

.nav {
  display: flex;
  align-items: center;
  gap: 20px;
}

.nav a {
  color: #cccccc;
  text-decoration: none;
  padding: 16px 4px;
  border-bottom: 3px solid transparent;
}

.nav a:hover {
  color: #ffffff;
}

.nav a.active,
.nav a.router-link-active {
  color: #ffffff;
  border-bottom: 3px solid #0d6efd;
}

.btn-logout {
  background-color: #dc3545;
  color: #ffffff;
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
}

.btn-logout:hover {
  background-color: #bb2d3b;
}

.main {
  margin-top: 30px;
  margin-bottom: 40px;
}
</style>
