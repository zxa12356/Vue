<template>
  <div class="layout">
    <header class="header">
      <div class="container header-inner">
        <span class="logo">Информационная система «Отель»</span>
        <div class="role-bar">
          <label for="role-select">Роль пользователя:</label>
          <select id="role-select" v-model="currentRole">
            <option value="admin">Администратор</option>
            <option value="guest">Гость</option>
            <option value="manager">Менеджер</option>
          </select>
        </div>
      </div>
    </header>

    <main class="container main">
      <!-- 1. АДМИНИСТРАТОР -->
      <section v-if="currentRole === 'admin'">
        <div class="box">
          <h1>Панель администратора: Добавление номера</h1>
          <hr class="divider" />
          <form @submit.prevent="addRoom" class="admin-form">
            <input v-model="newRoom.number" type="text" placeholder="Номер (напр. 101)" required />
            <select v-model="newRoom.type">
              <option value="Стандарт">Стандарт</option>
              <option value="Комфорт">Комфорт</option>
              <option value="Люкс">Люкс</option>
            </select>
            <input v-model.number="newRoom.capacity" type="number" min="1" max="10" placeholder="Мест" required />
            <input v-model.number="newRoom.price" type="number" min="500" step="100" placeholder="Цена / ночь" required />
            <button type="submit" class="btn-primary">Добавить номер</button>
          </form>
        </div>

        <div class="box">
          <h2>Управление номерным фондом</h2>
          <hr class="divider" />
          <table v-if="rooms.length" class="table">
            <thead>
              <tr><th>Номер</th><th>Категория</th><th>Мест</th><th>Цена</th><th>Статус</th><th>Действие</th></tr>
            </thead>
            <tbody>
              <tr v-for="room in rooms" :key="room.id">
                <td>№{{ room.number }}</td><td>{{ room.type }}</td><td>{{ room.capacity }}</td>
                <td>{{ room.price }} ₽</td><td>{{ room.status }}</td>
                <td><button @click="deleteRoom(room.id)" class="btn-danger">Удалить</button></td>
              </tr>
            </tbody>
          </table>
          <p v-else class="empty">Номерной фонд пуст. Добавьте первый номер выше.</p>
        </div>
      </section>

      <!-- 2. ГОСТЬ -->
      <section v-if="currentRole === 'guest'">
        <div class="box">
          <h1>Каталог номеров для бронирования</h1>
          <hr class="divider" />
          <div v-if="rooms.length" class="rooms-grid">
            <div v-for="room in rooms" :key="room.id" class="room-card">
              <div class="room-head"><strong>Номер №{{ room.number }}</strong><span class="room-type">{{ room.type }}</span></div>
              <p>Вместимость: {{ room.capacity }} чел.</p>
              <p>Стоимость: <strong>{{ room.price }} ₽ / ночь</strong></p>
              <p>Статус: <span :class="room.status === 'Свободен' ? 'text-ok' : 'text-busy'">{{ room.status }}</span></p>
              <div v-if="room.status === 'Свободен'" class="book-area">
                <input v-model="guestNames[room.id]" type="text" placeholder="Введите ваше ФИО" />
                <button @click="bookRoom(room)" class="btn-primary">Забронировать</button>
              </div>
            </div>
          </div>
          <p v-else class="empty">Доступных номеров пока нет. Добавьте их в роли «Администратор».</p>
        </div>

        <div class="box">
          <h2>Мои заявки на бронирование</h2>
          <hr class="divider" />
          <table v-if="bookings.length" class="table">
            <thead><tr><th>Номер</th><th>ФИО гостя</th><th>Статус заявки</th></tr></thead>
            <tbody>
              <tr v-for="b in bookings" :key="b.id">
                <td>№{{ b.roomNumber }}</td><td>{{ b.guestName }}</td><td><strong>{{ b.status }}</strong></td>
              </tr>
            </tbody>
          </table>
          <p v-else class="empty">У вас пока нет заявок на бронирование.</p>
        </div>
      </section>

      <!-- 3. МЕНЕДЖЕР -->
      <section v-if="currentRole === 'manager'">
        <div class="box">
          <h1>Панель менеджера: Заявки на бронирование</h1>
          <hr class="divider" />
          <table v-if="bookings.length" class="table">
            <thead><tr><th>Номер</th><th>Гость</th><th>Статус заявки</th><th>Решение</th></tr></thead>
            <tbody>
              <tr v-for="b in bookings" :key="b.id">
                <td>№{{ b.roomNumber }}</td><td>{{ b.guestName }}</td><td>{{ b.status }}</td>
                <td>
                  <div v-if="b.status === 'На рассмотрении'" class="actions">
                    <button @click="processBooking(b, 'Подтверждено')" class="btn-success">Подтвердить</button>
                    <button @click="processBooking(b, 'Отклонено')" class="btn-danger">Отклонить</button>
                  </div>
                  <span v-else class="empty">Обработано</span>
                </td>
              </tr>
            </tbody>
          </table>
          <p v-else class="empty">Новых заявок на бронирование нет.</p>
        </div>

        <div class="box">
          <h2>Текущие статусы номеров</h2>
          <hr class="divider" />
          <table v-if="rooms.length" class="table">
            <thead><tr><th>Номер</th><th>Категория</th><th>Текущий статус</th><th>Изменить статус</th></tr></thead>
            <tbody>
              <tr v-for="room in rooms" :key="room.id">
                <td>№{{ room.number }}</td><td>{{ room.type }}</td><td>{{ room.status }}</td>
                <td>
                  <select v-model="room.status">
                    <option value="Свободен">Свободен</option>
                    <option value="Забронирован">Забронирован</option>
                    <option value="Занят">Занят</option>
                    <option value="На уборке">На уборке</option>
                  </select>
                </td>
              </tr>
            </tbody>
          </table>
          <p v-else class="empty">Номера ещё не добавлены.</p>
        </div>
      </section>
    </main>
  </div>
</template>

<script>
export default {
  data() {
    return {
      currentRole: 'admin',
      rooms: [],
      bookings: [],
      guestNames: {},
      newRoom: { number: '', type: 'Стандарт', capacity: 2, price: 3000 }
    }
  },
  methods: {
    addRoom() {
      if (!this.newRoom.number.trim()) return
      this.rooms.push({ id: Date.now(), ...this.newRoom, number: this.newRoom.number.trim(), status: 'Свободен' })
      this.newRoom = { number: '', type: 'Стандарт', capacity: 2, price: 3000 }
    },
    deleteRoom(id) {
      this.rooms = this.rooms.filter((r) => r.id !== id)
    },
    bookRoom(room) {
      const name = (this.guestNames[room.id] || '').trim()
      if (!name) return alert('Укажите ФИО для бронирования.')
      room.status = 'Забронирован'
      this.bookings.push({ id: Date.now(), roomId: room.id, roomNumber: room.number, guestName: name, status: 'На рассмотрении' })
      this.guestNames[room.id] = ''
    },
    processBooking(booking, decision) {
      booking.status = decision
      const room = this.rooms.find((r) => r.id === booking.roomId)
      if (room) room.status = decision === 'Подтверждено' ? 'Занят' : 'Свободен'
    }
  }
}
</script>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: Arial, sans-serif; background: #f2f3f5; color: #222; font-size: 15px; line-height: 1.5; }
.container { max-width: 960px; margin: 0 auto; padding: 0 20px; }
.header { background: #2b3035; color: #fff; border-bottom: 1px solid #1d2124; }
.header-inner { display: flex; justify-content: space-between; align-items: center; height: 56px; }
.logo { font-size: 19px; font-weight: bold; }
.role-bar { display: flex; align-items: center; gap: 10px; font-size: 14px; }
.role-bar select, .admin-form input, .admin-form select, .book-area input { padding: 7px 10px; border-radius: 4px; border: 1px solid #ccc; font-size: 14px; }
.main { margin: 30px auto 40px; }
.box { background: #fff; border: 1px solid #dcdcdc; border-radius: 4px; padding: 25px; margin-bottom: 20px; }
h1, h2 { font-size: 20px; font-weight: normal; }
.divider { border: none; border-top: 1px solid #eee; margin: 15px 0 20px; }
.admin-form { display: flex; flex-wrap: wrap; gap: 10px; }
.table { width: 100%; border-collapse: collapse; }
.table th, .table td { padding: 10px 12px; border: 1px solid #e0e0e0; text-align: left; }
.table th { background: #f8f9fa; }
.rooms-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 15px; }
.room-card { border: 1px solid #dcdcdc; border-radius: 4px; padding: 15px; background: #fafafa; }
.room-head { display: flex; justify-content: space-between; margin-bottom: 10px; font-size: 16px; }
.room-type { background: #e9ecef; padding: 2px 8px; border-radius: 3px; font-size: 13px; }
.room-card p { margin-bottom: 6px; font-size: 14px; }
.text-ok { color: #198754; font-weight: bold; }
.text-busy { color: #dc3545; font-weight: bold; }
.book-area { margin-top: 12px; display: flex; flex-direction: column; gap: 8px; }
button { border: none; padding: 7px 14px; border-radius: 4px; font-size: 14px; cursor: pointer; color: #fff; }
.btn-primary { background: #0d6efd; }
.btn-success { background: #198754; }
.btn-danger { background: #dc3545; }
.actions { display: flex; gap: 8px; }
.empty { color: #666; }
</style>
