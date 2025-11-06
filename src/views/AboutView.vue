<template>
    <div class="about">
        <h1>О проекте</h1>
        
        <Card title="Vue 3 Демонстрационный проект" text="Этот проект создан для демонстрации основных концепций Vue 3">
            <div class="features">
                <h4>Используемые технологии:</h4>
                <ul>
                    <li>Vue 3 Composition API</li>
                    <li>Vue Router для навигации</li>
                    <li>Props для передачи данных</li>
                    <li>Emit для обработки событий</li>
                    <li>Slots для гибких компонентов</li>
                </ul>
            </div>
            
            <template #footer>
                <div class="footer-content">
                    <button @click="goHome" class="home-btn">На главную</button>
                    <small>Создано для образовательных целей</small>
                </div>
            </template>
        </Card>
    </div>
</template>

<script setup>
import { useRouter } from 'vue-router'
import Card from '../components/Card.vue'

const router = useRouter()

function goHome() {
    router.push('/')
}
</script>

<style scoped>
.about {
    max-width: 800px;
    margin: 0 auto;
}

.features {
    margin: 20px 0;
}

.features h4 {
    margin-bottom: 15px;
    color: #333;
}

.features ul {
    list-style: none;
    padding-left: 0;
}

.features li {
    padding: 8px 0;
    border-bottom: 1px solid #eee;
    color: #666;
}

.features li:before {
    content: "✓ ";
    color: #4caf50;
    font-weight: bold;
}

.footer-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.home-btn {
    background: #007bff;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 6px;
    cursor: pointer;
    transition: background 0.2s ease;
}

.home-btn:hover {
    background: #0056b3;
}
</style>