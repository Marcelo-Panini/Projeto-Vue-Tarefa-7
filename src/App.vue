<template>
  <main class="container">
    <h1>Projeto Vue - Tarefa 7</h1>
    <div class="card">
      <h3> Contador de Cliques</h3>
      <p class="numero">{{ numero }}</p>
      <div class="actions">
        <button @click="numero++" class="btn-add">Clique</button>
        <button @click="numero = 0" class="btn-reset">Resetar</button>
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref } from 'vue'
const numero = ref(0)
</script>

<style scoped>
.container { text-align: center; font-family: sans-serif; margin-top: 50px; }
.card { border: 1px solid #ddd; padding: 20px; border-radius: 12px; display: inline-block; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
.numero { font-size: 3.5rem; color: #42b883; font-weight: bold; margin: 20px 0; }
button { padding: 10px 20px; cursor: pointer; border: none; border-radius: 6px; font-weight: bold; margin: 0 5px; }
.btn-add { background: #42b883; color: white; }
.btn-reset { background: #e74c3c; color: white; }
</style>