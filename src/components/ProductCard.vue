<template>
    <article class="product-card">
        <div class="card-image">
            <img
                :src="props.image || '/placeholder-image.jpg'"
                :alt="props.title"
                class="image"
                @click="handleQuickView"
            />
            <div class="card-badges">
                <span v-if="props.discount > 0" class="badge discount">
                    -{{ props.discount }}%
                </span>
                <span v-if="!props.inStock" class="badge out-of-stock">
                    Нет в наличии
                </span>
            </div>
            <button class="quick-view-btn" @click="handleQuickView">
                👁 Быстрый просмотр
            </button>
        </div>

        <div class="card-content">
            <h3 class="product-title">{{ props.title }}</h3>

            <div class="rating" v-if="props.rating > 0">
                <div class="stars">
                    <span
                        v-for="star in 5"
                        :key="star"
                        class="star"
                        :class="{ filled: star <= Math.round(props.rating) }"
                    >
                        ★
                    </span>
                </div>
                <span class="rating-value">{{ props.rating }}</span>
            </div>

            <div class="pricing">
                <div class="price-row">
                    <span class="current-price">{{ finalPrice.toLocaleString() }} ₽</span>
                    <span v-if="props.discount > 0" class="original-price">
                        {{ props.price.toLocaleString() }} ₽
                    </span>
                </div>
            </div>

            <div class="card-actions">
                <button
                    class="add-to-cart-btn"
                    :class="{ disabled: !props.inStock }"
                    :disabled="!props.inStock"
                    @click="addToCart"
                >
                    <span class="btn-icon">🛒</span>
                    {{ props.inStock ? 'В корзину' : 'Нет в наличии' }}
                </button>
            </div>
        </div>
    </article>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
    title: { type: String, required: true },
    price: { type: Number, required: true },
    image: { type: String, default: '' },
    inStock: { type: Boolean, default: true },
    discount: { type: Number, default: 0 },
    rating: { type: Number, default: 0 }
})

const emit = defineEmits(['add-to-cart', 'quick-view'])

const finalPrice = computed(() => {
    return props.price - (props.price * props.discount) / 100
})

function addToCart() {
    emit('add-to-cart', {
        title: props.title,
        price: props.price,
        finalPrice: finalPrice.value,
        image: props.image
    })
}

function handleQuickView() {
    emit('quick-view', {
        title: props.title,
        price: props.price,
        image: props.image,
        rating: props.rating
    })
}
</script>

<style scoped>
.product-card {
    background: #fff;
    border-radius: 16px;
    padding: 16px;
    box-shadow: 0 2px 16px rgba(0, 0, 0, 0.08);
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    border: 1px solid #f0f0f0;
    display: flex;
    flex-direction: column;
    height: 100%;
    position: relative;
    overflow: hidden;
}

.product-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.12);
}

.card-image {
    position: relative;
    margin-bottom: 12px;
    border-radius: 12px;
    overflow: hidden;
    background: #f8f9fa;
}

.image {
    width: 100%;
    height: 200px;
    object-fit: contain;
    transition: transform 0.3s ease;
    cursor: pointer;
}

.product-card:hover .image {
    transform: scale(1.05);
}

.card-badges {
    position: absolute;
    top: 8px;
    left: 8px;
    display: flex;
    flex-direction: column;
    gap: 4px;
}

.badge {
    padding: 4px 8px;
    border-radius: 6px;
    font-size: 12px;
    font-weight: 600;
    line-height: 1;
}

.badge.discount {
    background: #ff4444;
    color: white;
}

.badge.out-of-stock {
    background: #666;
    color: white;
}

.quick-view-btn {
    position: absolute;
    bottom: -40px;
    left: 50%;
    transform: translateX(-50%);
    background: rgba(0, 0, 0, 0.8);
    color: white;
    border: none;
    padding: 8px 12px;
    border-radius: 20px;
    font-size: 12px;
    cursor: pointer;
    transition: all 0.3s ease;
    backdrop-filter: blur(10px);
}

.product-card:hover .quick-view-btn {
    bottom: 8px;
}

.quick-view-btn:hover {
    background: rgba(0, 0, 0, 0.9);
}

.card-content {
    flex-grow: 1;
    margin-bottom: 16px;
}

.product-title {
    font-size: 15px;
    line-height: 1.4;
    color: #1a1a1a;
    margin: 0 0 8px 0;
    font-weight: 500;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
}

.rating {
    display: flex;
    align-items: center;
    gap: 6px;
    margin-bottom: 12px;
}

.stars {
    display: flex;
    gap: 1px;
}

.star {
    color: #ddd;
    font-size: 14px;
    transition: color 0.2s ease;
}

.star.filled {
    color: #ffb800;
}

.rating-value {
    font-size: 12px;
    color: #666;
}

.pricing {
    margin-bottom: 8px;
}

.price-row {
    display: flex;
    align-items: center;
    gap: 8px;
}

.current-price {
    font-size: 20px;
    font-weight: 700;
    color: #1a1a1a;
}

.original-price {
    font-size: 14px;
    color: #999;
    text-decoration: line-through;
}

.card-actions {
    margin-top: auto;
}

.add-to-cart-btn {
    width: 100%;
    background: #007bff;
    color: white;
    border: none;
    border-radius: 12px;
    padding: 12px 16px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s ease;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
}

.add-to-cart-btn:hover:not(.disabled) {
    background: #0056b3;
    transform: translateY(-1px);
    box-shadow: 0 4px 12px rgba(0, 123, 255, 0.3);
}

.add-to-cart-btn:active:not(.disabled) {
    transform: translateY(0);
}

.add-to-cart-btn.disabled {
    background: #ccc;
    cursor: not-allowed;
    transform: none;
}

.btn-icon {
    font-size: 16px;
}

@media (max-width: 768px) {
    .product-card {
        padding: 12px;
        border-radius: 12px;
    }

    .image {
        height: 160px;
    }

    .current-price {
        font-size: 18px;
    }

    .add-to-cart-btn {
        padding: 10px 12px;
        font-size: 13px;
    }
}
</style>