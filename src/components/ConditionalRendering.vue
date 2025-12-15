<template>
  <div class="conditional-rendering">
    <h2>Conditional Rendering (Renderização Condicional)</h2>

    <!-- v-if, v-else-if, v-else -->
    <div>
      <button @click="tipo = 'A'">Tipo A</button>
      <button @click="tipo = 'B'">Tipo B</button>
      <button @click="tipo = 'C'">Tipo C</button>

      <p v-if="tipo === 'A'">Você selecionou o Tipo A</p>
      <p v-else-if="tipo === 'B'">Você selecionou o Tipo B</p>
      <p v-else>Você selecionou o Tipo C</p>
    </div>

    <!-- v-show (elemento sempre renderizado, apenas oculta com CSS) -->
    <div>
      <button @click="mostrar = !mostrar">Toggle v-show</button>
      <p v-show="mostrar">Este elemento usa v-show</p>
    </div>

    <!-- v-if com múltiplos elementos -->
    <button @click="logado = !logado">
      {{ logado ? 'Logout' : 'Login' }}
    </button>

    <div v-if="logado">
      <h3>Bem-vindo de volta!</h3>
      <p>Você está logado no sistema.</p>
    </div>
    <div v-else>
      <h3>Faça login</h3>
      <p>Por favor, faça login para continuar.</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ConditionalRendering',
  data () {
    return {
      tipo: 'A',
      mostrar: true,
      logado: false
    }
  }
}
</script>

<style scoped>
.conditional-rendering {
  padding: 20px;
  border: 2px solid #e74c3c;
  margin: 10px;
  border-radius: 8px;
}
button {
  margin: 5px;
  padding: 8px 12px;
  cursor: pointer;
}
</style>
