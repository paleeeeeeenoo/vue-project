<template>
    <div id="app">
        <nav>
            <RouterLink to="/">Главная</RouterLink> |
            <RouterLink to="/about">О проекте</RouterLink>
        </nav>
        <RouterView />
    </div>
</template>

<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: #f5f5f5;
    color: #333;
}

#app {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
}

nav {
    margin-bottom: 30px;
    padding: 20px;
    background: white;
    border-radius: 12px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

nav a {
    text-decoration: none;
    color: #007bff;
    font-weight: 500;
    margin: 0 10px;
}

nav a:hover {
    color: #0056b3;
}

nav a.router-link-active {
    color: #0056b3;
    border-bottom: 2px solid #007bff;
}
</style>