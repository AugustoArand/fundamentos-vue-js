<template>
  <div class="lifecycle-hooks">
    <h2>Lifecycle Hooks (Ciclo de Vida)</h2>

    <div class="logs">
      <h3>Log de Eventos do Ciclo de Vida:</h3>
      <ul>
        <li v-for="(log, index) in logs" :key="index" :class="log.tipo">
          <strong>{{ log.hook }}:</strong> {{ log.mensagem }}
        </li>
      </ul>
    </div>

    <div class="actions">
      <h3>Ações:</h3>
      <button @click="atualizarContador">
        Atualizar Contador ({{ contador }})
      </button>
      <button @click="mostrarFilho = !mostrarFilho">
        {{ mostrarFilho ? 'Destruir' : 'Criar' }} Componente Filho
      </button>
    </div>

    <!-- Componente filho para demonstrar unmounted -->
    <div v-if="mostrarFilho" class="filho">
      <p>Componente Filho Montado</p>
    </div>

    <div class="info">
      <h3>Explicação dos Hooks:</h3>
      <ul>
        <li><strong>beforeCreate:</strong> Antes da instância ser criada</li>
        <li><strong>created:</strong> Instância criada, data e methods disponíveis</li>
        <li><strong>beforeMount:</strong> Antes de montar no DOM</li>
        <li><strong>mounted:</strong> Componente montado no DOM (acesso ao $el)</li>
        <li><strong>beforeUpdate:</strong> Antes de atualizar o DOM</li>
        <li><strong>updated:</strong> DOM atualizado</li>
        <li><strong>beforeUnmount:</strong> Antes de desmontar (Vue 3)</li>
        <li><strong>unmounted:</strong> Componente desmontado (Vue 3)</li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: 'LifecycleHooks',
  data () {
    return {
      logs: [],
      contador: 0,
      mostrarFilho: false
    }
  },

  // Hook: Antes de criar a instância
  beforeCreate () {
    console.log('beforeCreate: data e methods ainda não estão disponíveis')
  },

  // Hook: Instância criada
  created () {
    this.adicionarLog('created', 'Instância criada! data e methods disponíveis', 'criacao')
    console.log('created: pode fazer chamadas de API aqui')
  },

  // Hook: Antes de montar no DOM
  beforeMount () {
    this.adicionarLog('beforeMount', 'Prestes a ser montado no DOM', 'montagem')
    console.log('beforeMount: template pronto mas ainda não renderizado')
  },

  // Hook: Componente montado
  mounted () {
    this.adicionarLog('mounted', 'Componente montado! DOM está disponível', 'montagem')
    console.log('mounted: pode acessar this.$el e manipular o DOM')

    // Exemplo: fazer uma requisição após montar
    setTimeout(() => {
      this.adicionarLog('mounted', 'Dados carregados após 1 segundo', 'acao')
    }, 1000)
  },

  // Hook: Antes de atualizar
  beforeUpdate () {
    // Não adicionar log aqui para evitar loop infinito
    console.log('beforeUpdate: bom para acessar o DOM antes das mudanças')
  },

  // Hook: Depois de atualizar
  updated () {
    // Não adicionar log aqui para evitar loop infinito
    console.log('updated: DOM reflete os novos dados')
  },

  // Hook: Antes de desmontar (Vue 3)
  beforeUnmount () {
    console.log('beforeUnmount: ainda pode acessar o componente')
  },

  // Hook: Componente desmontado (Vue 3)
  unmounted () {
    console.log('unmounted: limpar timers, listeners, etc.')
  },

  methods: {
    adicionarLog (hook, mensagem, tipo) {
      this.logs.push({
        hook,
        mensagem,
        tipo,
        timestamp: new Date().toLocaleTimeString()
      })
    },
    atualizarContador () {
      this.contador++
    }
  }
}
</script>

<style scoped>
.lifecycle-hooks {
  padding: 20px;
  border: 2px solid #8e44ad;
  margin: 10px;
  border-radius: 8px;
}
.logs {
  background-color: #f8f9fa;
  padding: 15px;
  border-radius: 4px;
  margin-bottom: 20px;
  max-height: 300px;
  overflow-y: auto;
}
.logs ul {
  list-style-type: none;
  padding: 0;
}
.logs li {
  padding: 8px;
  margin: 5px 0;
  border-radius: 4px;
  border-left: 4px solid;
}
.logs li.criacao {
  background-color: #d1f2eb;
  border-color: #1abc9c;
}
.logs li.montagem {
  background-color: #d6eaf8;
  border-color: #3498db;
}
.logs li.atualizacao {
  background-color: #fadbd8;
  border-color: #e74c3c;
}
.logs li.acao {
  background-color: #fcf3cf;
  border-color: #f39c12;
}
.actions button {
  padding: 10px 15px;
  margin: 5px;
  cursor: pointer;
  border: 1px solid #ddd;
  background-color: white;
  border-radius: 4px;
}
.actions button:hover {
  background-color: #f0f0f0;
}
.filho {
  margin: 15px 0;
  padding: 15px;
  background-color: #e8f8f5;
  border: 2px dashed #1abc9c;
  border-radius: 4px;
}
.info {
  margin-top: 20px;
  padding: 15px;
  background-color: #f9f9f9;
  border-radius: 4px;
}
.info ul {
  list-style-type: disc;
  padding-left: 20px;
}
.info li {
  margin: 8px 0;
}
</style>
