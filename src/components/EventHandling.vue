<template>
  <div class="event-handling">
    <h2>Event Handling (Manipulação de Eventos)</h2>

    <!-- Evento de clique simples -->
    <button @click="incrementar">Cliques: {{ cliques }}</button>

    <!-- Evento com parâmetro -->
    <button @click="saudar('Vue.js')">Saudar</button>

    <!-- Evento de input -->
    <input @input="atualizarTexto" :value="texto" placeholder="Digite algo">
    <p>Você digitou: {{ texto }}</p>

    <!-- Modificadores de evento -->
    <button @click.once="alertaUmaVez">Alerta apenas uma vez</button>

    <!-- Evento de mouse -->
    <div
      @mouseenter="mouseEnter = true"
      @mouseleave="mouseEnter = false"
      class="hover-area"
    >
      {{ mouseEnter ? 'Mouse dentro!' : 'Passe o mouse aqui' }}
    </div>
  </div>
</template>

<script>
export default {
  name: 'EventHandling',
  data () {
    return {
      cliques: 0,
      texto: '',
      mouseEnter: false
    }
  },
  methods: {
    incrementar () {
      this.cliques++
    },
    saudar (nome) {
      alert(`Olá, ${nome}!`)
    },
    atualizarTexto (event) {
      this.texto = event.target.value
    },
    alertaUmaVez () {
      alert('Este alerta aparece apenas uma vez!')
    }
  }
}
</script>

<style scoped>
.event-handling {
  padding: 20px;
  border: 2px solid #3498db;
  margin: 10px;
  border-radius: 8px;
}
button {
  margin: 5px;
  padding: 10px 15px;
  cursor: pointer;
}
.hover-area {
  padding: 20px;
  background-color: #ecf0f1;
  margin: 10px 0;
  border-radius: 5px;
  text-align: center;
  transition: background-color 0.3s;
}
.hover-area:hover {
  background-color: #3498db;
  color: white;
}
</style>
