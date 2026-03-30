<template>
  <div class="container">
    <div class="title">Desserts</div>
    <div class="goods">
      <div class="good" v-for="item in data" :key="item.name">
        <img :src="resolveImage(item.image.desktop)" alt="" class="goodImage"/>
        <div
          v-if="getItemQuantity(item.name) === 0"
          class="addToCart"
          @click="handleAdd(item)"
        >
          <img src="../assets/images/icon-add-to-cart.svg" alt="">Add to Cart
        </div>
        <div v-else class="add">
          <span @click="handleDecrease(item.name)"><img src="../assets/images/icon-decrement-quantity.svg" alt=""></span>
          <p>{{ getItemQuantity(item.name) }}</p>
          <span @click="handleAdd(item)"><img src="../assets/images/icon-increment-quantity.svg" alt=""></span>
        </div>
        <div class="goodInfo">
          <div class="goodcategory">{{ item.category }}</div>
          <div class="goodName">{{ item.name }}</div>
          <div class="goodPrice">{{ item.price }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import data from '../assets/data.json'

type CartItem = {
  name: string
  price: string
  quantity: number
}

type ProductPayload = {
  name: string
  price: string
}

const props = defineProps<{
  cartList: CartItem[]
}>()

const emit = defineEmits<{
  addToCart: [product: ProductPayload]
  decreaseCartItem: [productName: string]
}>()

const imageModules = import.meta.glob('../assets/images/*', {
  eager: true,
  import: 'default',
}) as Record<string, string>

const resolveImage = (imagePath: string) => {
  const fileName = imagePath.split('/').pop()
  if (!fileName) return ''
  return imageModules[`../assets/images/${fileName}`] ?? ''
}

const getItemQuantity = (productName: string) => {
  return props.cartList.find((item) => item.name === productName)?.quantity ?? 0
}

const handleAdd = (item: ProductPayload) => {

  emit('addToCart', {
    name: item.name,
    price: item.price,
  })
}

const handleDecrease = (productName: string) => {
  emit('decreaseCartItem', productName)
}
</script>

<style scoped>
*{
  box-sizing: border-box;
  padding: 0;
  margin: 0;
}
.container {
  width: 100%;
  max-width: 800px;
  height: 1185px;
  display: flex;
  flex-direction: column;
  gap: 32px;
}
.title {
  width: 100%;
  align-self: flex-start;
  font-size: 56px;
  line-height: 1.2;
  font-weight: 700;
  color: #260f08;
  text-align: left;
}
.goods {
  width: 100%;
  height: 1105px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(3, 1fr);
  row-gap: 32px;
  column-gap: 24px;
}
.good {
  display: flex;
  flex-direction: column;
  gap: 38px;
  position: relative;
}
.goodImage {
  width: 100%;
  height: 240px;
  border-radius: 8px;
}
.addToCart {
  position: absolute;
  bottom: 90px;
  left: 45px;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 160px;
  height: 44px;
  gap: 8px;
  background-color: #fff;
  padding: 12px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  line-height: auto;
  color: #260f08;
  border: 1.5px solid #ad8a85;
  transition: all 0.3s ease;
}
.add span {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  background-color: #c73b0f;
  border: 1.5px solid white;
  border-radius: 50%;
  cursor: pointer;
}
.add {
  position: absolute;
  bottom: 90px;
  left: 45px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 160px;
  height: 44px;
  background-color: #c73b0f;
  padding: 12px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  line-height: auto;
  color: #ffffff;
  border: 1.5px solid #c73b0f;
  transition: all 0.3s ease;
  z-index: 10086;
}
.addToCart img{
  width: 20px;
  height: 20px;
}
.addToCart:hover {
  color: #c73b0f;
  border: 1.5px solid #c73b0f;
}
.goodInfo {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
}
.goodcategory {
  font-size: 14px;
  line-height: auto;
  font-weight: 400;
  color: #87635a;
}
.goodName {
  font-size: 16px;
  line-height: auto;
  font-weight: 600;
  color: #260f08;
}
.goodPrice {
  font-size: 16px;
  line-height: auto;
  font-weight: 600;
  color: #c73b0f;
}
</style>
