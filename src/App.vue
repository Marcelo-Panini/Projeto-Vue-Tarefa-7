<template>
  <main class="container">
    <h1>Projeto Vue - Tarefa 7</h1>

    <nav class="tabs">
      <button @click="abaAtiva = 'contador'" :class="{ active: abaAtiva === 'contador' }">Contador</button>
      <button @click="abaAtiva = 'tarefas'" :class="{ active: abaAtiva === 'tarefas' }">Lista de Tarefas</button>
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
            @keyup.enter="handleAcao" 
            :placeholder="editandoIndex !== null ? 'Editando tarefa...' : 'O que precisa ser feito?'"
          >
          <button @click="handleAcao" class="btn-primary">
            {{ editandoIndex !== null ? 'Salvar' : 'Add' }}
          </button>
          <button v-if="editandoIndex !== null" @click="cancelarEdicao" class="btn-outline">Cancelar</button>
        </div>

        <ul class="lista">
          <li v-for="(tarefa, index) in tarefas" :key="index" class="item-tarefa">
            <span>{{ tarefa }}</span>
            <div class="btns-acoes">
              <button @click="iniciarEdicao(index)" class="btn-edit">✏️</button>
              <button @click="removerTarefa(index)" class="btn-delete">🗑️</button>
            </div>
          </li>
          <p v-if="tarefas.length === 0" style="color: #999; text-align: center;">Sem tarefas.</p>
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
const editandoIndex = ref(null)

const handleAcao = () => {
  if (!novaTarefa.value.trim()) return

  if (editandoIndex.value !== null) {
  
    tarefas.value[editandoIndex.value] = novaTarefa.value
    editandoIndex.value = null
  } else {
  
    tarefas.value.push(novaTarefa.value)
  }
  novaTarefa.value = ''
}

const iniciarEdicao = (index) => {
  novaTarefa.value = tarefas.value[index]
  editandoIndex.value = index
}

const cancelarEdicao = () => {
  novaTarefa.value = ''
  editandoIndex.value = null
}

const removerTarefa = (index) => {
  if (confirm('Deseja realmente excluir esta tarefa?')) {
    tarefas.value.splice(index, 1)
  }
}
</script>

<style scoped>
.container { text-align: center; max-width: 500px; margin: 50px auto; font-family: sans-serif; }
.tabs { margin-bottom: 20px; display: flex; justify-content: center; gap: 10px; }
.tabs button { padding: 10px 20px; cursor: pointer; border: 1px solid #ddd; background: #f9f9f9; border-radius: 5px; transition: 0.3s; }
.tabs button.active { background: #42b883; color: white; border-color: #42b883; font-weight: bold; }

.card { border: 1px solid #ddd; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); background: white; }
.numero { font-size: 3rem; color: #42b883; font-weight: bold; }

.input-group { display: flex; gap: 5px; margin-bottom: 20px; }
input { flex: 1; padding: 12px; border: 2px solid #eee; border-radius: 8px; outline: none; }
input:focus { border-color: #42b883; }

.lista { list-style: none; padding: 0; }
.item-tarefa { 
  display: flex; 
  justify-content: space-between; 
  align-items: center; 
  padding: 12px; 
  border-bottom: 1px solid #f0f0f0; 
  transition: background 0.2s;
}
.item-tarefa:hover { background: #fcfcfc; }

.btns-acoes button { background: none; border: none; cursor: pointer; font-size: 1.1rem; padding: 0 5px; }

.btn-primary { background: #42b883; color: white; border: none; padding: 10px 20px; border-radius: 8px; cursor: pointer; font-weight: bold; }
.btn-outline { background: white; border: 1px solid #ddd; padding: 10px; border-radius: 8px; cursor: pointer; }
</style>