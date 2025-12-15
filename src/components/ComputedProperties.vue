<template>
  <div class="computed-properties">
    <h2>Computed Properties (Propriedades Computadas)</h2>

    <!-- Exemplo de computed property -->
    <div>
      <input v-model="primeiroNome" placeholder="Primeiro nome">
      <input v-model="sobrenome" placeholder="Sobrenome">
      <p><strong>Nome completo:</strong> {{ nomeCompleto }}</p>
    </div>

    <!-- Computed com lógica mais complexa -->
    <div>
      <h3>Lista de Tarefas</h3>
      <div v-for="tarefa in tarefas" :key="tarefa.id">
        <input type="checkbox" v-model="tarefa.concluida" :id="'tarefa-' + tarefa.id">
        <label :for="'tarefa-' + tarefa.id">{{ tarefa.texto }}</label>
      </div>

      <p><strong>Total de tarefas:</strong> {{ totalTarefas }}</p>
      <p><strong>Tarefas concluídas:</strong> {{ tarefasConcluidas }}</p>
      <p><strong>Tarefas pendentes:</strong> {{ tarefasPendentes }}</p>
      <p><strong>Progresso:</strong> {{ progresso }}%</p>
    </div>

    <!-- Filtro com computed -->
    <div>
      <h3>Filtrar Produtos</h3>
      <input v-model="filtro" placeholder="Buscar produto">
      <ul>
        <li v-for="produto in produtosFiltrados" :key="produto.id">
          {{ produto.nome }} - {{ produto.preco }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ComputedProperties',
  data () {
    return {
      primeiroNome: 'João',
      sobrenome: 'Silva',
      tarefas: [
        { id: 1, texto: 'Estudar Vue.js', concluida: false },
        { id: 2, texto: 'Fazer exercícios', concluida: true },
        { id: 3, texto: 'Criar projeto', concluida: false }
      ],
      filtro: '',
      produtos: [
        { id: 1, nome: 'Notebook', preco: 'R$ 3.500' },
        { id: 2, nome: 'Mouse', preco: 'R$ 50' },
        { id: 3, nome: 'Teclado', preco: 'R$ 150' },
        { id: 4, nome: 'Monitor', preco: 'R$ 800' }
      ]
    }
  },
  computed: {
    nomeCompleto () {
      return `${this.primeiroNome} ${this.sobrenome}`
    },
    totalTarefas () {
      return this.tarefas.length
    },
    tarefasConcluidas () {
      return this.tarefas.filter(t => t.concluida).length
    },
    tarefasPendentes () {
      return this.tarefas.filter(t => !t.concluida).length
    },
    progresso () {
      if (this.totalTarefas === 0) return 0
      return Math.round((this.tarefasConcluidas / this.totalTarefas) * 100)
    },
    produtosFiltrados () {
      return this.produtos.filter(produto =>
        produto.nome.toLowerCase().includes(this.filtro.toLowerCase())
      )
    }
  }
}
</script>

<style scoped>
.computed-properties {
  padding: 20px;
  border: 2px solid #f39c12;
  margin: 10px;
  border-radius: 8px;
}
input[type="text"] {
  padding: 8px;
  margin: 5px;
}
input[type="checkbox"] {
  margin-right: 8px;
}
label {
  cursor: pointer;
}
ul {
  list-style-type: none;
  padding-left: 0;
}
li {
  padding: 5px;
  background-color: #f8f9fa;
  margin: 5px 0;
  border-radius: 4px;
}
</style>
