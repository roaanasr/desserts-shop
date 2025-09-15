<template>
  <div class="container">
    <div class="products">
      <h2 class="title">Desserts</h2>
      <div class="grid">
        <div 
          v-for="item in products" 
          :key="item.id"
          class="card"
        >
          <img :src="item.image.thumbnail" alt="" class="product-img" />
          <p class="product-name">{{ item.name }}</p>
          <p class="product-price">${{ item.price.toFixed(2) }}</p>
          <button @click="addToCart(item)" class="btn">
            Add to Cart
          </button>
        </div>
      </div>
    </div>

    <div class="cart">
      <h2 class="cart-title">Your Cart ({{ cartCount }})</h2>
      <ul class="cart-list">
        <li 
          v-for="(c, index) in cart" 
          :key="index" 
          class="cart-item"
        >
          <span>{{ c.name }} x{{ c.qty }}</span>
          <span>${{ (c.price * c.qty).toFixed(2) }}</span>
        </li>
      </ul>
      <hr />
      <p class="total">Order Total: ${{ totalPrice.toFixed(2) }}</p>
      <p class="note">This is a carbon-neutral delivery</p>
      <button class="btn confirm" @click="confirmOrder">Confirm Order</button>

    </div>

    <div v-if="showModal" class="modal-overlay">
      <div class="modal">
        <h2 class="modal-title">✔ Order Confirmed</h2>
        <p class="modal-sub">We hope you enjoy your food!</p>
        <ul class="modal-list">
          <li v-for="c in cart" :key="c.id" class="modal-item">
            <span>{{ c.name }} x{{ c.qty }}</span>
            <span>${{ (c.price * c.qty).toFixed(2) }}</span>
          </li>
        </ul>
        <hr />
        <p class="total">Order Total: ${{ totalPrice.toFixed(2) }}</p>
        <button class="btn confirm" @click="startNewOrder">Start New Order</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue"

const products = ref([])
const cart = ref([])
const showModal = ref(false)

onMounted(async () => {
  const res = await fetch("data.json")
  const data = await res.json()

  products.value = data.map((product, index) => ({
    ...product,
    id: product.id || index + 1, 
  }))
})

const addToCart = (item) => {
  const existing = cart.value.find(c => c.id === item.id)

  if (existing) {
    existing.qty++
  } else {
    cart.value.push({ ...item, qty: 1 })
  }
}
const confirmOrder = () => {
  if (cart.value.length > 0) {
    showModal.value = true
  }
  console.log('Modal should show:', showModal.value)
  
}
const startNewOrder = () => {
  cart.value = []
  showModal.value = false
}

const cartCount = computed(() => cart.value.reduce((acc, c) => acc + c.qty, 0))
const totalPrice = computed(() => cart.value.reduce((acc, c) => acc + c.price * c.qty, 0))
</script>

<style>



.container {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 20px;
  padding: 20px;
  background: #faf7f2;
  min-height: 100vh;
  font-family: Arial, sans-serif;
  width: 1000px;
}


.products .title {
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 15px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr); 
  gap: 15px;
  align-items: stretch;
}

.card {
  background: #fff;
  border-radius: 12px;
  padding: 12px;
  text-align: center;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);

  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
}

.product-img {
  width: 100%;
  height: 120px;
  object-fit: cover;
  border-radius: 8px;
  margin-bottom: 10px;
}

.product-name {
  font-weight: 600;
  margin: 5px 0;
}

.product-price {
  color: #555;
  margin-bottom: 10px;
}

.btn {
  background: hsl(14, 86%, 42%);
  color: #fff;
  border: none;
  padding: 8px 14px;
  border-radius: 20px;
  cursor: pointer;
  transition: 0.2s;
}

.btn:hover {
  opacity: 0.9;
}

.confirm {
  width: 100%;
  margin-top: 10px;
}


.cart {
  background: #fff;
  border-radius: 12px;
  padding: 15px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}

.cart-title {
  font-size: 20px;
  font-weight: bold;
  margin-bottom: 15px;
}

.cart-list {
  list-style: none;
  padding: 0;
  margin: 0 0 10px 0;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
}

.total {
  font-weight: 600;
  margin: 10px 0;
}

.note {
  font-size: 12px;
  color: green;
  margin-bottom: 10px;
}


.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal {
  background: #fff;
  border-radius: 12px;
  padding: 20px;
  width: 400px;
  max-width: 90%;
  text-align: center;
}


@media (max-width: 992px) {
  .container {
    grid-template-columns: 1fr; 
  }
  .grid {
    grid-template-columns: repeat(2, 1fr); 
  }
}

@media (max-width: 576px) {
  .grid {
    grid-template-columns: 1fr; 
  }
  .products .title {
    font-size: 20px;
  }
  .cart {
    margin-top: 20px;
  }
}
</style>
