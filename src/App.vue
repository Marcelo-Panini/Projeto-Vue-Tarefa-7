<template>
  <main class="container">
    <h1>Projeto Vue - Tarefa 7</h1>

    <nav class="tabs">
      <button 
        @click="abaAtiva = 'contador'" 
        :class="{ active: abaAtiva === 'contador' }"
      >
        Contador
      </button>
      <button 
        @click="abaAtiva = 'tarefas'" 
        :class="{ active: abaAtiva === 'tarefas' }"
      >
        Lista de Tarefas
      </button>
    </nav>

    <div class="card">
      <div v-if="abaAtiva === 'contador'">
        <h3> Contador de Cliques</h3>
        <p class="numero">{{ numero }}</p>
        <button @click="numero++" class="btn-primary">Clique</button>
        <button @click="numero = 0" class="btn-outline">Resetar</button>
      </div>

      <div v-else>
        <h3> Minhas Tarefas</h3>
        <div class="input-group">
          <input 
            v-model="novaTarefa" 
            @keyup.enter="adicionarTarefa" 
            placeholder="O que precisa ser feito?"
          >
          <button @click="adicionarTarefa" class="btn-primary">Add</button>
        </div>

        <ul class="lista">
          <li v-for="(tarefa, index) in tarefas" :key="index">
            {{ tarefa }}
          </li>
          <p v-if="tarefas.length === 0" style="color: #999;">Sem tarefas.</p>
        </ul>
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref } from 'vue'


const abaAtiva = ref('contador')
const numero = ref(0)
const tarefas = ref([])
const novaTarefa = ref('')


const adicionarTarefa = () => {
  if (novaTarefa.value.trim()) {
    tarefas.value.push(novaTarefa.value)
    novaTarefa.value = ''
  }
}
</script>

<style scoped>
.container { text-align: center; max-width: 500px; margin: 50px auto; font-family: sans-serif; }
.tabs { margin-bottom: 20px; display: flex; justify-content: center; gap: 10px; }
.tabs button { padding: 10px 20px; cursor: pointer; border: 1px solid #ddd; background: #f9f9f9; border-radius: 5px; }
.tabs button.active { background: #42b883; color: white; border-color: #42b883; font-weight: bold; }
.card { border: 1px solid #ddd; padding: 30px; border-radius: 12px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }
.numero { font-size: 3rem; color: #42b883; font-weight: bold; }
.input-group { display: flex; gap: 5px; margin-bottom: 20px; }
input { flex: 1; padding: 10px; border: 1px solid #ddd; border-radius: 5px; }
.lista { list-style: none; padding: 0; text-align: left; }
li { padding: 10px; border-bottom: 1px solid #eee; color: #333; }
.btn-primary { background: #42b883; color: white; border: none; padding: 10px 15px; border-radius: 5px; cursor: pointer; }
.btn-outline { background: transparent; border: 1px solid #999; padding: 10px 15px; border-radius: 5px; cursor: pointer; margin-left: 5px; }
</style>