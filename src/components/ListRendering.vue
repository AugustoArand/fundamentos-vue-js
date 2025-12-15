<template>
  <div class="list-rendering">
    <h2>List Rendering (Renderização de Listas)</h2>

    <!-- v-for com array -->
    <h3>Frutas:</h3>
    <ul>
      <li v-for="(fruta, index) in frutas" :key="index">
        {{ index + 1 }}. {{ fruta }}
      </li>
    </ul>

    <!-- v-for com array de objetos -->
    <h3>Usuários:</h3>
    <ul>
      <li v-for="usuario in usuarios" :key="usuario.id">
        <strong>{{ usuario.nome }}</strong> - {{ usuario.idade }} anos
      </li>
    </ul>

    <!-- v-for com objeto -->
    <h3>Informações do Produto:</h3>
    <ul>
      <li v-for="(valor, chave) in produto" :key="chave">
        {{ chave }}: {{ valor }}
      </li>
    </ul>

    <!-- Adicionar item à lista -->
    <div>
      <input v-model="novaFruta" @keyup.enter="adicionarFruta" placeholder="Nova fruta">
      <button @click="adicionarFruta">Adicionar</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ListRendering',
  data () {
    return {
      frutas: ['Maçã', 'Banana', 'Laranja', 'Uva'],
      usuarios: [
        { id: 1, nome: 'João', idade: 25 },
        { id: 2, nome: 'Maria', idade: 30 },
        { id: 3, nome: 'Pedro', idade: 28 }
      ],
      produto: {
        nome: 'Notebook',
        preco: 'R$ 3.500,00',
        marca: 'Dell',
        estoque: 15
      },
      novaFruta: ''
    }
  },
  methods: {
    adicionarFruta () {
      if (this.novaFruta.trim()) {
        this.frutas.push(this.novaFruta)
        this.novaFruta = ''
      }
    }
  }
}
</script>

<style scoped>
.list-rendering {
  padding: 20px;
  border: 2px solid #9b59b6;
  margin: 10px;
  border-radius: 8px;
}
ul {
  list-style-type: none;
  padding-left: 0;
}
li {
  padding: 5px;
  margin: 5px 0;
  background-color: #f8f9fa;
  border-radius: 4px;
}
input {
  padding: 8px;
  margin-right: 5px;
}
button {
  padding: 8px 12px;
  cursor: pointer;
}
</style>
