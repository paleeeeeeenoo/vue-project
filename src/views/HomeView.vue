<template>
    <div class="home">
        <h1>Каталог товаров</h1>
        
        <div class="products-grid">
            <ProductCard
                v-for="product in products"
                :key="product.id"
                :title="product.title"
                :price="product.price"
                :discount="product.discount"
                :rating="product.rating"
                :image="product.image"
                :in-stock="product.inStock"
                @add-to-cart="handleAddToCart"
                @quick-view="handleQuickView"
            />
        </div>

        <div class="cart-section">
            <h4>Корзина ({{ cart.length }}):</h4>
            <ul>
                <li v-for="(item, index) in cart" :key="index">
                    {{ item.title }} — {{ item.finalPrice.toLocaleString() }} ₽
                </li>
            </ul>
        </div>

        <!-- Пример использования слотов -->
        <div class="cards-demo">
            <Card title="Vue 3" text="Современный фреймворк для интерфейсов">
                <button @click="showAlert('Vue 3')">Подробнее</button>
                <template #footer>
                    <small>Рекомендуется для изучения</small>
                </template>
            </Card>

            <Card title="React" text="Библиотека от Facebook">
                <a href="#" @click.prevent="showAlert('React')">Открыть документацию</a>
            </Card>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import ProductCard from '../components/ProductCard.vue'
import Card from '../components/Card.vue'

const router = useRouter()
const cart = ref([])

const products = ref([
    {
        id: 1,
        title: "Смартфон Samsung Galaxy S23",
        price: 59990,
        oldPrice: 69990,
        rating: 4.8,
        image: "/src/assets/img/samsung-s23.png",
        inStock: true,
        discount: 0
    },
    {
        id: 2,
        title: "Механическая клавиатура",
        price: 3500,
        oldPrice: 5990,
        rating: 4.5,
        image: "/src/assets/img/keyboard.png",
        inStock: false,
        discount: 10
    },
    {
        id: 3,
        title: "Игровая мышь Razer DeathAdder",
        price: 4500,
        rating: 4.7,
        image: "/src/assets/img/mouse.png",
        inStock: true,
        discount: 15
    },
    {
        id: 4,
        title: "Беспроводные наушники",
        price: 2000,
        rating: 4.3,
        image: "/src/assets/img/over-ear.png",
        inStock: true,
        discount: 20
    }
])

function handleAddToCart(product) {
    cart.value.push(product)
}

function handleQuickView(product) {
    router.push(`/product/${product.id}`)
}

function showAlert(framework) {
    alert(`Вы выбрали: ${framework}`)
}
</script>

<style scoped>
.home {
    max-width: 1200px;
    margin: 0 auto;
}

.products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 20px;
    margin: 30px 0;
}

.cart-section {
    background: white;
    padding: 20px;
    border-radius: 12px;
    margin: 30px 0;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.cart-section h4 {
    margin-bottom: 15px;
    color: #333;
}

.cart-section ul {
    list-style: none;
}

.cart-section li {
    padding: 8px 0;
    border-bottom: 1px solid #eee;
}

.cards-demo {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
    margin-top: 40px;
}
</style>