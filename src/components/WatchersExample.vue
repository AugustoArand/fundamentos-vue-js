<template>
  <div class="watchers-example">
    <h2>Watchers (Observadores)</h2>

    <!-- Watcher simples -->
    <div>
      <h3>Busca com Delay</h3>
      <input v-model="termoBusca" placeholder="Digite para buscar...">
      <p v-if="buscando">Buscando...</p>
      <p v-else-if="resultadoBusca">Resultado: {{ resultadoBusca }}</p>
    </div>

    <!-- Watcher com objeto -->
    <div>
      <h3>Monitorar Objeto</h3>
      <input v-model="usuario.nome" placeholder="Nome">
      <input v-model="usuario.email" placeholder="Email">
      <p v-if="mudancasDetectadas">Mudanças detectadas no usuário!</p>
    </div>

    <!-- Watcher com validação -->
    <div>
      <h3>Validação de Senha</h3>
      <input
        type="password"
        v-model="senha"
        placeholder="Digite sua senha"
      >
      <p :class="{ 'senha-forte': senhaForte, 'senha-fraca': !senhaForte }">
        {{ mensagemSenha }}
      </p>
    </div>

    <!-- Contador com limite -->
    <div>
      <h3>Contador com Limite</h3>
      <button @click="contador++">Incrementar ({{ contador }})</button>
      <p v-if="avisoLimite" class="aviso">⚠️ Você atingiu o limite!</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'WatchersExample',
  data () {
    return {
      termoBusca: '',
      buscando: false,
      resultadoBusca: '',
      timeoutId: null,
      usuario: {
        nome: '',
        email: ''
      },
      mudancasDetectadas: false,
      senha: '',
      senhaForte: false,
      mensagemSenha: '',
      contador: 0,
      avisoLimite: false
    }
  },
  watch: {
    // Watcher simples com delay (debounce)
    termoBusca (novoValor) {
      this.buscando = true
      this.resultadoBusca = ''

      // Cancela o timeout anterior
      if (this.timeoutId) {
        clearTimeout(this.timeoutId)
      }

      // Simula busca após 1 segundo
      this.timeoutId = setTimeout(() => {
        if (novoValor) {
          this.resultadoBusca = `Resultados para "${novoValor}"`
        }
        this.buscando = false
      }, 1000)
    },

    // Watcher profundo (deep) para objetos
    usuario: {
      handler (novoUsuario) {
        console.log('Usuário modificado:', novoUsuario)
        this.mudancasDetectadas = true
        setTimeout(() => {
          this.mudancasDetectadas = false
        }, 2000)
      },
      deep: true
    },

    // Watcher com validação
    senha (novaSenha) {
      if (novaSenha.length === 0) {
        this.mensagemSenha = ''
        this.senhaForte = false
      } else if (novaSenha.length < 6) {
        this.mensagemSenha = 'Senha muito curta'
        this.senhaForte = false
      } else if (novaSenha.length < 10) {
        this.mensagemSenha = 'Senha média'
        this.senhaForte = false
      } else {
        this.mensagemSenha = 'Senha forte!'
        this.senhaForte = true
      }
    },

    // Watcher com lógica condicional
    contador (novoValor) {
      if (novoValor >= 10) {
        this.avisoLimite = true
        alert('Você chegou ao limite de 10!')
      } else {
        this.avisoLimite = false
      }
    }
  }
}
</script>

<style scoped>
.watchers-example {
  padding: 20px;
  border: 2px solid #e67e22;
  margin: 10px;
  border-radius: 8px;
}
input {
  padding: 8px;
  margin: 5px;
  width: 200px;
}
button {
  padding: 10px 15px;
  cursor: pointer;
  margin: 5px;
}
.senha-forte {
  color: green;
  font-weight: bold;
}
.senha-fraca {
  color: red;
}
.aviso {
  color: orange;
  font-weight: bold;
  background-color: #fff3cd;
  padding: 10px;
  border-radius: 4px;
}
</style>
