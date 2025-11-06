<template>
    <div class="card">
        <div class="card-header" v-if="$slots.header">
            <slot name="header"></slot>
        </div>
        <div class="card-body">
            <h3 v-if="title">{{ title }}</h3>
            <p v-if="text">{{ text }}</p>
            <slot></slot>
        </div>
        <div class="card-footer" v-if="$slots.footer">
            <slot name="footer"></slot>
        </div>
    </div>
</template>

<script setup>
defineProps({
    title: String,
    text: String
})
</script>

<style scoped>
.card {
    background: white;
    border-radius: 12px;
    padding: 20px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    margin: 10px 0;
}

.card-header {
    border-bottom: 1px solid #eee;
    padding-bottom: 10px;
    margin-bottom: 15px;
}

.card-footer {
    border-top: 1px solid #eee;
    padding-top: 10px;
    margin-top: 15px;
}

.card-body h3 {
    margin-bottom: 10px;
    color: #333;
}

.card-body p {
    color: #666;
    line-height: 1.5;
}
</style>