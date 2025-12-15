<template>
  <div class="data-binding">
    <h2>Data Binding (Vinculação de Dados)</h2>

    <!-- Interpolação de texto -->
    <p>Mensagem: {{ mensagem }}</p>
    <p>Contador: {{ contador }}</p>

    <!-- Binding de atributos com v-bind ou : -->
    <img :src="imagemUrl" :alt="imagemAlt" width="100">
    <a :href="link">Link dinâmico</a>

    <!-- Binding bidirecional com v-model -->
    <div>
      <input v-model="nome" placeholder="Digite seu nome">
      <p>Olá, {{ nome }}!</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DataBinding',
  data () {
    return {
      mensagem: 'Bem-vindo ao Vue.js!',
      contador: 42,
      imagemUrl: 'https://vuejs.org/images/logo.png',
      imagemAlt: 'Logo Vue.js',
      link: 'https://vuejs.org',
      nome: ''
    }
  }
}
</script>

<style scoped>
.data-binding {
  padding: 20px;
  border: 2px solid #42b983;
  margin: 10px;
  border-radius: 8px;
}
</style>
