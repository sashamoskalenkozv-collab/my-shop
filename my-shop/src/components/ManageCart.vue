<template>
  <aside class="cart">
    <div class="cart-header">
      <div>
        <span class="cart-label">Ваше замовлення</span>
        <h2>Кошик покупок</h2>
      </div>
      <span v-if="cartItems.length > 0" class="cart-count">{{ cartItems.length }}</span>
    </div>

    <p v-if="cartItems.length === 0" class="empty-cart">Кошик порожній</p>

    <ul v-else class="cart-list">
      <li v-for="(item, index) in cartItems" :key="index" class="cart-item">
        <img :src="item.image" :alt="item.name" class="cart-image" />
        <div class="cart-info">
          <span class="item-name">{{ item.name }}</span>
          <span class="item-price">{{ item.price }} грн</span>
        </div>
        <button type="button" class="remove-button" aria-label="Видалити товар" @click="removeItem(index)">×</button>
      </li>
    </ul>

    <div v-if="cartItems.length > 0" class="cart-footer">
      <span>Загальна сума</span>
      <strong>{{ totalPrice }} грн</strong>
    </div>
  </aside>
</template>

<script>
import { inject } from "vue"

export default {
  setup() {
    const cartItems = inject("cartItems")
    const totalPrice = inject("totalPrice")
    const removeItem = inject("removeItem")
    return { cartItems, totalPrice, removeItem }
  },
}
</script>

<style scoped>
.cart {
  width: 100%;
  max-width: 600px;
  margin: 0 auto 28px;
  overflow: hidden;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  background: #ffffff;
  box-shadow: 0 10px 30px rgba(15, 32, 56, 0.08);
}

.cart-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 18px 20px;
  border-bottom: 1px solid #edf2f7;
}

.cart-header h2 {
  margin: 2px 0 0;
  text-align: left;
  color: #171717;
  font-size: 20px;
}

.cart-label {
  color: #7b8aa3;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.cart-count {
  display: grid;
  width: 34px;
  height: 34px;
  place-items: center;
  border-radius: 50%;
  background: #b91c1c;
  color: #fff;
  font-weight: 700;
}

.empty-cart {
  margin: 0;
  padding: 26px 20px;
  color: #7b8aa3;
  text-align: center;
}

.cart-list {
  margin: 0;
  padding: 8px 20px;
  list-style: none;
}

.cart-item {
  display: grid;
  grid-template-columns: 58px minmax(0, 1fr) 34px;
  align-items: center;
  gap: 12px;
  padding: 12px 0;
  border-bottom: 1px solid #f0f4f8;
}

.cart-item:last-child {
  border-bottom: 0;
}

.cart-image {
  width: 58px;
  height: 58px;
  border-radius: 10px;
  object-fit: cover;
  background: #edf2f7;
}

.cart-info {
  display: flex;
  flex-direction: column;
  gap: 5px;
  min-width: 0;
}

.item-name {
  overflow: hidden;
  color: #26364d;
  font-weight: 600;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.item-price {
  color: #b91c1c;
  font-weight: 700;
}

.remove-button {
  width: 34px;
  height: 34px;
  border: 0;
  border-radius: 50%;
  background: #fff0f0;
  color: #d9534f;
  font-size: 20px;
  cursor: pointer;
}

.cart-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 20px;
  background: #f4f7fb;
  color: #596176;
}

.cart-footer strong {
  color: #0f2038;
  font-size: 18px;
}

@media (max-width: 480px) {
  .cart-item {
    grid-template-columns: 50px minmax(0, 1fr) 32px;
  }

  .cart-image {
    width: 50px;
    height: 50px;
  }
}
</style>
