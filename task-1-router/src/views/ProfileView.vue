<template>
  <div class="box">
    <h1>Профиль пользователя</h1>
    <hr class="divider" />
    <table class="info-table">
      <tr>
        <td class="label-col">Имя пользователя:</td>
        <td><strong>{{ user }}</strong></td>
      </tr>
      <tr>
        <td class="label-col">Статус:</td>
        <td>Авторизован</td>
      </tr>
    </table>
  </div>
</template>

<script>
export default {
  data() {
    return {
      user: localStorage.getItem('user') || 'Гость'
    }
  }
}
</script>

<style scoped>
.box {
  background-color: #ffffff;
  border: 1px solid #dcdcdc;
  border-radius: 4px;
  padding: 25px;
}

h1 {
  font-size: 24px;
  font-weight: normal;
}

.divider {
  border: none;
  border-top: 1px solid #eeeeee;
  margin: 15px 0;
}

.info-table {
  border-collapse: collapse;
  width: 100%;
  max-width: 450px;
}

.info-table td {
  padding: 8px 0;
  border-bottom: 1px solid #f0f0f0;
}

.label-col {
  color: #666666;
  width: 180px;
}
</style>
