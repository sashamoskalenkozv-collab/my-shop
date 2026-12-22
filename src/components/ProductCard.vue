<template>
  <article class="product-card">
    <div class="image-wrap">
      <img :src="image" :alt="name" class="product-image" />
      <span class="category">Популярне</span>
    </div>

    <div class="card-body">
      <h2>{{ name }}</h2>
      <p class="description">{{ description }}</p>

      <div class="card-footer">
        <p class="price">{{ price }} <span>грн</span></p>
        <button class="buy-button" type="button" @click="addToCart">Купити</button>
      </div>
    </div>
  </article>
</template>

<script>
import { inject } from "vue";

export default {
  props: {
    name: String,
    description: String,
    price: Number,
    image: String,
  },
  setup(props) {
    const addToCart = inject("addToCart");

    function handleAddToCart() {
      addToCart({ name: props.name, price: props.price, image: props.image });
    }

    return { addToCart: handleAddToCart };
  },
};
</script>

<style scoped>
.product-card {
  width: 280px;
  overflow: hidden;
  border: 1px solid #e7e2e2;
  border-radius: 18px;
  background: #fff;
  box-shadow: 0 10px 28px rgba(20, 20, 20, 0.08);
  transition: transform 0.22s ease, box-shadow 0.22s ease;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 18px 38px rgba(20, 20, 20, 0.14);
}

.image-wrap {
  position: relative;
  height: 210px;
  overflow: hidden;
  background: #f2f2f2;
}

.product-image {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
  transition: transform 0.35s ease;
}

.product-card:hover .product-image {
  transform: scale(1.04);
}

.category {
  position: absolute;
  top: 14px;
  left: 14px;
  padding: 7px 10px;
  border-radius: 999px;
  background: #171717;
  color: #fff;
  font-size: 11px;
  font-weight: 800;
}

.card-body {
  padding: 18px;
}

h2 {
  min-height: 48px;
  margin: 0 0 8px;
  color: #171717;
  font-size: 17px;
  line-height: 1.35;
}

.description {
  min-height: 42px;
  margin: 0;
  color: #777;
  font-size: 13px;
  line-height: 1.55;
}

.card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-top: 16px;
  padding-top: 14px;
  border-top: 1px solid #eee;
}

.price {
  margin: 0;
  color: #b91c1c;
  font-size: 20px;
  font-weight: 800;
}

.price span {
  font-size: 12px;
}

.buy-button {
  height: 40px;
  padding: 0 16px;
  border: 0;
  border-radius: 10px;
  background: #b91c1c;
  color: #fff;
  font-weight: 800;
  cursor: pointer;
  box-shadow: 0 8px 18px rgba(185, 28, 28, 0.24);
  transition: 0.2s ease;
}

.buy-button:hover {
  background: #171717;
  transform: translateY(-2px);
}

@media (max-width: 640px) {
  .product-card {
    width: 100%;
  }
}
</style>
