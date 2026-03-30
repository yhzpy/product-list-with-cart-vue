<template>
  <div class="largeContainer">
    <div class="container">
      <h2 class="yourCart">Your Cart ({{ cartCount }})</h2>
      <div v-if="cartList.length === 0" class="cartGoods">
        <img
          src="../assets/images/illustration-empty-cart.svg"
          alt="Empty cart illustration"
          class="emptyImage"
        >
        <div class="emptyCart">Your added items will appear here</div>
      </div>
      <div v-else class="cartGoods cartGoodsList">
        <div v-for="item in cartList" :key="item.name" class="cartRow">
          <div class="cartName">{{ item.name }}</div>
          <div class="cartMeta">{{ item.quantity }} x {{ item.price }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
type CartItem = {
  name: string
  price: string
  quantity: number
}

defineProps<{
  cartList: CartItem[]
  cartCount: number
}>()
</script>

<style scoped>
* {
  box-sizing: border-box;
  padding: 0;
  margin: 0;
}

.container {
  width: 384px;
  min-height: 300px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  flex-shrink: 0;
  gap: 24px;
  padding: 24px;
  margin-top: 36px;
  border-radius: 12px;
  background-color: #fff !important;
}

.yourCart {
  width: 100%;
  font-size: 24px;
  line-height: 1.25;
  font-weight: 700;
  color: #c73b0f;
}

.cartGoods {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16px;
}

.cartGoodsList {
  align-items: flex-start;
  gap: 12px;
}

.cartRow {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding-bottom: 12px;
  border-bottom: 1px solid #f4edeb;
}

.cartName {
  font-size: 14px;
  font-weight: 600;
  color: #260f08;
}

.cartMeta {
  font-size: 14px;
  font-weight: 400;
  color: #87635a;
}

.emptyImage {
  width: 128px;
  height: auto;
}

.emptyCart {
  font-size: 14px;
  line-height: 1.4;
  font-weight: 600;
  color: #87635a;
}
</style>
