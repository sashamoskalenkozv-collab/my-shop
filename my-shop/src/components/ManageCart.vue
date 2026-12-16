<template>
  <aside class="cart">
    <div class="cart-header">
      <div>
        <span class="cart-label">Ваше замовлення</span>
        <h2>Кошик покупок</h2>
      </div>
      <span v-if="cartItems.length > 0" class="cart-count">
        {{ cartItems.length }}
      </span>
    </div>

    <p v-if="cartItems.length === 0" class="empty-cart">
      Кошик порожній
    </p>

    <ul v-else class="cart-list">
      <li v-for="(item, index) in cartItems" :key="index" class="cart-item">
        <img :src="item.image" :alt="item.name" class="cart-image" />

        <div class="cart-info">
          <span class="item-name">{{ item.name }}</span>
          <span class="item-price">{{ item.price }} грн</span>
        </div>

        <button
          type="button"
          class="remove-button"
          aria-label="Видалити товар"
          @click="removeItem(index)"
        >
          ×
        </button>
      </li>
    </ul>

    <div v-if="cartItems.length > 0" class="cart-footer">
      <span>Загальна сума</span>
      <strong>{{ totalPrice }} грн</strong>
    </div>
  </aside>
</template>

<script>
import { inject } from "vue";

export default {
  setup() {
    const cartItems = inject("cartItems");
    const totalPrice = inject("totalPrice");
    const removeItem = inject("removeItem");

    return { cartItems, totalPrice, removeItem };
  },
};
</script>

<style scoped>
.cart {
  width: 100%;
  max-width: 600px;
  margin: 0 auto 28px;
  box-sizing: border-box;
  overflow: hidden;
  border: 1px solid #e7eaf1;
  border-radius: 16px;
  background: #ffffff;
  box-shadow: 0 10px 30px rgba(23, 32, 51, 0.08);
}

.cart-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 18px 20px;
  border-bottom: 1px solid #edf0f5;
}

.cart-header h2 {
  margin: 2px 0 0;
  text-align: left;
  color: #172033;
  font-size: 20px;
}

.cart-label {
  color: #8a94a6;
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
  background: #6c63ff;
  color: #ffffff;
  font-weight: 700;
}

.empty-cart {
  margin: 0;
  padding: 26px 20px;
  color: #8a94a6;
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
  border-bottom: 1px solid #f0f2f6;
}

.cart-item:last-child {
  border-bottom: 0;
}

.cart-image {
  width: 58px;
  height: 58px;
  border-radius: 10px;
  object-fit: cover;
  background: #f3f5f8;
}

.cart-info {
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.item-name {
  overflow: hidden;
  color: #2d3444;
  font-weight: 600;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.item-price {
  color: #28a745;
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
  line-height: 1;
  cursor: pointer;
  transition: 0.2s ease;
}

.remove-button:hover {
  background: #d9534f;
  color: #ffffff;
  transform: scale(1.05);
}

.cart-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 20px;
  background: #f7f8fb;
  color: #596176;
}

.cart-footer strong {
  color: #172033;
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
