<script setup lang="ts">
import { computed, ref } from 'vue'
import LeftBox from './components/leftBox.vue'
import RightBox from './components/rightBox.vue'

type CartItem = {
  name: string
  price: string
  quantity: number
}

const cartList = ref<CartItem[]>([])

const handleAddToCart = (product: { name: string; price: string }) => {
  const existing = cartList.value.find((item) => item.name === product.name)

  if (existing) {
    existing.quantity += 1
    return
  }

  cartList.value.push({
    name: product.name,
    price: product.price,
    quantity: 1,
  })
}

const handleDecreaseCartItem = (productName: string) => {
  const target = cartList.value.find((item) => item.name === productName)
  if (!target) return

  if (target.quantity <= 1) {
    cartList.value = cartList.value.filter((item) => item.name !== productName)
    return
  }

  target.quantity -= 1
}

const cartCount = computed(() => {
  return cartList.value.reduce((sum, item) => sum + item.quantity, 0)
})
</script>

<template>
  <div class="container">
    <div class="containerBox">
      <LeftBox
        :cart-list="cartList"
        @add-to-cart="handleAddToCart"
        @decrease-cart-item="handleDecreaseCartItem"
      />
      <RightBox :cart-list="cartList" :cart-count="cartCount" />
    </div>
  </div>
</template>

<style scoped>
.container {
  min-height: 100vh;
  width: 100%;
  padding: 24px 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  background-color: #fcf8f6;
}
.containerBox {
  width: min(1216px, 100%);
  min-height: 1185px;
  display: grid;
  grid-template-columns: minmax(0, 800px) 384px;
  align-items: flex-start;
  justify-content: center;
  gap: 32px;
}
</style>
