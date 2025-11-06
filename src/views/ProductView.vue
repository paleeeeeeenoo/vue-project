<template>
    <div class="product-view">
        <div class="breadcrumb">
            <RouterLink to="/">Главная</RouterLink> / 
            <span>Товар №{{ route.params.id }}</span>
        </div>

        <div class="product-detail" v-if="currentProduct">
            <div class="product-image">
                <img :src="currentProduct.image || '/placeholder-image.jpg'" :alt="currentProduct.title">
            </div>
            <div class="product-info">
                <h1>{{ currentProduct.title }}</h1>
                
                <div class="rating" v-if="currentProduct.rating > 0">
                    <div class="stars">
                        <span
                            v-for="star in 5"
                            :key="star"
                            class="star"
                            :class="{ filled: star <= Math.round(currentProduct.rating) }"
                        >
                            ★
                        </span>
                    </div>
                    <span class="rating-value">{{ currentProduct.rating }}</span>
                </div>

                <div class="pricing">
                    <span class="current-price">{{ calculateFinalPrice(currentProduct).toLocaleString() }} ₽</span>
                    <span v-if="currentProduct.discount > 0" class="original-price">
                        {{ currentProduct.price.toLocaleString() }} ₽
                    </span>
                    <span v-if="currentProduct.discount > 0" class="discount-badge">
                        -{{ currentProduct.discount }}%
                    </span>
                </div>

                <div class="stock-status">
                    <span :class="['status', currentProduct.inStock ? 'in-stock' : 'out-of-stock']">
                        {{ currentProduct.inStock ? 'В наличии' : 'Нет в наличии' }}
                    </span>
                </div>

                <button 
                    class="buy-btn"
                    :disabled="!currentProduct.inStock"
                    @click="addToCart(currentProduct)"
                >
                    {{ currentProduct.inStock ? 'Добавить в корзину' : 'Товар недоступен' }}
                </button>

                <div class="description">
                    <h3>Описание товара</h3>
                    <p>Это демонстрационная страница товара №{{ route.params.id }}. Здесь могло бы быть подробное описание характеристик, фотографии, отзывы покупателей и другая полезная информация.</p>
                </div>
            </div>
        </div>

        <div v-else class="not-found">
            <h2>Товар не найден</h2>
            <p>Товар с ID {{ route.params.id }} не существует.</p>
            <RouterLink to="/" class="back-link">← Вернуться в каталог</RouterLink>
        </div>
    </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

// Имитация базы данных товаров
const products = [
    {
        id: 1,
        title: "Смартфон Samsung Galaxy S23",
        price: 59990,
        rating: 4.8,
        image: "/src/assets/img/samsung-s23.png",
        inStock: true,
        discount: 0
    },
    {
        id: 2,
        title: "Механическая клавиатура",
        price: 3500,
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
]

const currentProduct = computed(() => {
    return products.find(p => p.id === parseInt(route.params.id))
})

function calculateFinalPrice(product) {
    return product.price - (product.price * product.discount) / 100
}

function addToCart(product) {
    alert(`Товар "${product.title}" добавлен в корзину!`)
    // В реальном приложении здесь была бы логика добавления в корзину
}
</script>

<style scoped>
.product-view {
    max-width: 1000px;
    margin: 0 auto;
}

.breadcrumb {
    margin-bottom: 20px;
    color: #666;
}

.breadcrumb a {
    color: #007bff;
    text-decoration: none;
}

.breadcrumb a:hover {
    text-decoration: underline;
}

.product-detail {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 40px;
    background: white;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 2px 20px rgba(0,0,0,0.1);
}

.product-image img {
    width: 100%;
    height: 400px;
    object-fit: contain;
    border-radius: 8px;
    background: #f8f9fa;
}

.product-info h1 {
    font-size: 24px;
    margin-bottom: 15px;
    color: #333;
}

.rating {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 20px;
}

.stars {
    display: flex;
    gap: 2px;
}

.star {
    color: #ddd;
    font-size: 18px;
}

.star.filled {
    color: #ffb800;
}

.rating-value {
    font-size: 14px;
    color: #666;
}

.pricing {
    display: flex;
    align-items: center;
    gap: 15px;
    margin-bottom: 20px;
}

.current-price {
    font-size: 28px;
    font-weight: 700;
    color: #1a1a1a;
}

.original-price {
    font-size: 18px;
    color: #999;
    text-decoration: line-through;
}

.discount-badge {
    background: #ff4444;
    color: white;
    padding: 4px 8px;
    border-radius: 4px;
    font-size: 14px;
    font-weight: 600;
}

.stock-status {
    margin-bottom: 25px;
}

.status {
    padding: 8px 16px;
    border-radius: 6px;
    font-weight: 600;
}

.status.in-stock {
    background: #e8f5e8;
    color: #2e7d32;
}

.status.out-of-stock {
    background: #ffebee;
    color: #c62828;
}

.buy-btn {
    width: 100%;
    background: #007bff;
    color: white;
    border: none;
    padding: 15px;
    font-size: 16px;
    font-weight: 600;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.2s ease;
    margin-bottom: 25px;
}

.buy-btn:hover:not(:disabled) {
    background: #0056b3;
    transform: translateY(-1px);
}

.buy-btn:disabled {
    background: #ccc;
    cursor: not-allowed;
}

.description h3 {
    margin-bottom: 10px;
    color: #333;
}

.description p {
    line-height: 1.6;
    color: #666;
}

.not-found {
    text-align: center;
    padding: 60px 20px;
    background: white;
    border-radius: 12px;
    box-shadow: 0 2px 20px rgba(0,0,0,0.1);
}

.not-found h2 {
    color: #c62828;
    margin-bottom: 15px;
}

.back-link {
    display: inline-block;
    margin-top: 20px;
    color: #007bff;
    text-decoration: none;
}

.back-link:hover {
    text-decoration: underline;
}

@media (max-width: 768px) {
    .product-detail {
        grid-template-columns: 1fr;
        gap: 20px;
        padding: 20px;
    }
    
    .product-image img {
        height: 300px;
    }
}
</style>