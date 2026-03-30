# Vue 组件传值示例

下面这份示例是按照你当前项目结构写的：

- 父组件：`App.vue`
- 左侧商品列表：`leftBox.vue`
- 右侧购物车：`rightBox.vue`

这只是参考写法，不会影响你原来的代码。

## 1. 父组件维护共享状态

适合你这个场景的核心思路：

- 左组件负责触发“添加商品”“减少数量”
- 父组件负责保存购物车数据
- 右组件只负责展示购物车数据

```vue
<!-- App.vue 示例 -->
<script setup lang="ts">
import { computed, ref } from 'vue'
import LeftBox from './components/leftBox.vue'
import RightBox from './components/rightBox.vue'

type CartItem = {
  name: string
  price: number
  quantity: number
}

const cartList = ref<CartItem[]>([])

const handleAddToCart = (product: { name: string; price: number }) => {
  const existingItem = cartList.value.find((item) => item.name === product.name)

  if (existingItem) {
    existingItem.quantity += 1
    return
  }

  cartList.value.push({
    name: product.name,
    price: product.price,
    quantity: 1,
  })
}

const handleDecrease = (productName: string) => {
  const targetItem = cartList.value.find((item) => item.name === productName)
  if (!targetItem) return

  if (targetItem.quantity === 1) {
    cartList.value = cartList.value.filter((item) => item.name !== productName)
    return
  }

  targetItem.quantity -= 1
}

const cartCount = computed(() => {
  return cartList.value.reduce((total, item) => total + item.quantity, 0)
})
</script>

<template>
  <div class="container">
    <div class="containerBox">
      <LeftBox
        :cart-list="cartList"
        @add-to-cart="handleAddToCart"
        @decrease-cart-item="handleDecrease"
      />
      <RightBox :cart-list="cartList" :cart-count="cartCount" />
    </div>
  </div>
</template>
```

### 注意点

- 共享状态放在父组件，不要让两个子组件各自维护一份购物车。
- 左右子组件之间不要直接互相调用。
- 兄弟组件通信的标准方式就是：子组件 `emit` 给父组件，父组件再通过 `props` 往下传。

## 2. 左侧组件通过 emit 把动作交给父组件

```vue
<!-- leftBox.vue 示例 -->
<script setup lang="ts">
import data from '../assets/data.json'

type CartItem = {
  name: string
  price: number
  quantity: number
}

const props = defineProps<{
  cartList: CartItem[]
}>()

const emit = defineEmits<{
  addToCart: [product: { name: string; price: number }]
  decreaseCartItem: [productName: string]
}>()

const getItemQuantity = (productName: string) => {
  return props.cartList.find((item) => item.name === productName)?.quantity ?? 0
}

const handleAdd = (item: { name: string; price: number }) => {
  emit('addToCart', {
    name: item.name,
    price: item.price,
  })
}

const handleDecrease = (productName: string) => {
  emit('decreaseCartItem', productName)
}
</script>

<template>
  <div class="goods">
    <div class="good" v-for="item in data" :key="item.name">
      <div v-if="getItemQuantity(item.name) === 0" class="addToCart" @click="handleAdd(item)">
        Add to Cart
      </div>

      <div v-else class="add">
        <span @click="handleDecrease(item.name)">-</span>
        <p>{{ getItemQuantity(item.name) }}</p>
        <span @click="handleAdd(item)">+</span>
      </div>
    </div>
  </div>
</template>
```

### 注意点

- 不要用 `document.querySelector` 手动改 DOM 显示状态，这不是 Vue 推荐方式。
- 该显示 `Add to Cart` 还是数量控制器，应该由数据决定，比如 `quantity === 0`。
- `v-for` 尽量用稳定字段做 `key`，例如商品名或商品 id，不要优先用索引。
- `defineEmits` 里写清楚事件和参数，后面排错会轻松很多。

### TypeScript 新手拆解（重点看这段）

下面这两段是“给组件输入和输出加类型约束”：

```ts
const props = defineProps<{
  cartList: CartItem[]
}>()

const emit = defineEmits<{
  addToCart: [product: { name: string; price: number }]
  decreaseCartItem: [productName: string]
}>()
```

#### A. `defineProps` 是什么

```ts
const props = defineProps<{
  cartList: CartItem[]
}>()
```

可以理解成：

- 这个子组件会接收一个参数 `cartList`
- `cartList` 必须是 `CartItem[]`（购物项数组）

`CartItem[]` 的意思：

- `CartItem` 是单个商品对象类型
- `[]` 表示数组
- 合起来就是“商品对象数组”

例如：

```ts
type CartItem = {
  name: string
  price: number
  quantity: number
}
```

那 `cartList` 就应该长这样：

```ts
[
  { name: 'Cake', price: 6.5, quantity: 1 },
  { name: 'Waffle', price: 8, quantity: 2 },
]
```

#### B. `defineEmits` 是什么

```ts
const emit = defineEmits<{
  addToCart: [product: { name: string; price: number }]
  decreaseCartItem: [productName: string]
}>()
```

可以理解成：

- 这个子组件可以发出事件 `addToCart`
- 发 `addToCart` 时，必须带一个商品对象参数
- 这个子组件还可以发出事件 `decreaseCartItem`
- 发 `decreaseCartItem` 时，必须带一个字符串参数（商品名）

这里的写法：

```ts
addToCart: [product: { name: string; price: number }]
```

表示“事件参数列表”：

- `product` 是参数名（为了可读性）
- `{ name: string; price: number }` 是参数类型

实际调用时：

```ts
emit('addToCart', { name: item.name, price: item.price })
emit('decreaseCartItem', item.name)
```

#### C. TypeScript 会帮你拦错

- 事件名写错会报错
- 参数类型不对会报错
- 少传必需字段会报错

例如少了 `price`：

```ts
emit('addToCart', { name: item.name }) // 会报错
```

例如把字符串参数传成数字：

```ts
emit('decreaseCartItem', 123) // 会报错
```

#### D. 一句话记忆

- `props`：父组件传进来
- `emit`：子组件抛出去
- `defineProps<T>()`：声明“我接收什么”
- `defineEmits<T>()`：声明“我发出什么”

## 3. 右侧组件只负责展示 props

```vue
<!-- rightBox.vue 示例 -->
<script setup lang="ts">
type CartItem = {
  name: string
  price: number
  quantity: number
}

defineProps<{
  cartList: CartItem[]
  cartCount: number
}>()
</script>

<template>
  <div class="container">
    <h2 class="yourCart">Your Cart ({{ cartCount }})</h2>

    <div v-if="cartList.length === 0" class="cartGoods">
      <div class="emptyCart">Your added items will appear here</div>
    </div>

    <div v-else class="cartGoods">
      <div v-for="item in cartList" :key="item.name">
        <div>{{ item.name }}</div>
        <div>{{ item.quantity }} x ${{ item.price }}</div>
      </div>
    </div>
  </div>
</template>
```

### 注意点

- 展示组件尽量只收 `props`，不要在里面重复保存一份购物车状态。
- 如果右侧还能删除商品，也可以继续 `emit` 给父组件，不要直接改 `props`。
- 子组件里不要直接修改 `props`，这是 Vue 明确不推荐的。

## 4. 你现在这份代码最需要注意的地方

对应你当前项目，重点是这几个：

1. 左组件现在是通过 `querySelectorAll` 和 `style.display` 控制显示，这会绕开 Vue 的响应式系统。
2. 右组件现在还是静态内容，如果要联动购物车，它应该接收父组件传下来的 `props`。
3. 购物车数量、商品列表、总价这类共享数据，应该统一放在父组件。
4. `watch` 不是用来做兄弟组件传值的，优先用 `props + emit`。
5. 真要跨很多层组件共享状态，再考虑 `provide/inject` 或 Pinia。

## 5. 最简结论

- 父传子：`props`
- 子传父：`emit`
- 兄弟组件通信：父组件中转
- 你的购物车场景：状态放 `App.vue` 最合理