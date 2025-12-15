<template>
  <div class="form-handling">
    <h2>Form Handling (Manipulação de Formulários)</h2>

    <form @submit.prevent="enviarFormulario">
      <!-- Input de texto -->
      <div class="form-group">
        <label>Nome:</label>
        <input v-model="formulario.nome" type="text" required>
      </div>

      <!-- Input de email -->
      <div class="form-group">
        <label>Email:</label>
        <input v-model="formulario.email" type="email" required>
      </div>

      <!-- Input de número -->
      <div class="form-group">
        <label>Idade:</label>
        <input v-model.number="formulario.idade" type="number" min="0" max="120">
      </div>

      <!-- Textarea -->
      <div class="form-group">
        <label>Mensagem:</label>
        <textarea v-model="formulario.mensagem" rows="3"></textarea>
      </div>

      <!-- Select -->
      <div class="form-group">
        <label>País:</label>
        <select v-model="formulario.pais">
          <option value="">Selecione...</option>
          <option value="BR">Brasil</option>
          <option value="PT">Portugal</option>
          <option value="ES">Espanha</option>
          <option value="US">Estados Unidos</option>
        </select>
      </div>

      <!-- Checkboxes -->
      <div class="form-group">
        <label>Interesses:</label>
        <div>
          <label>
            <input type="checkbox" v-model="formulario.interesses" value="programacao">
            Programação
          </label>
          <label>
            <input type="checkbox" v-model="formulario.interesses" value="design">
            Design
          </label>
          <label>
            <input type="checkbox" v-model="formulario.interesses" value="marketing">
            Marketing
          </label>
        </div>
      </div>

      <!-- Radio buttons -->
      <div class="form-group">
        <label>Nível de Experiência:</label>
        <div>
          <label>
            <input type="radio" v-model="formulario.nivel" value="iniciante">
            Iniciante
          </label>
          <label>
            <input type="radio" v-model="formulario.nivel" value="intermediario">
            Intermediário
          </label>
          <label>
            <input type="radio" v-model="formulario.nivel" value="avancado">
            Avançado
          </label>
        </div>
      </div>

      <!-- Checkbox único -->
      <div class="form-group">
        <label>
          <input type="checkbox" v-model="formulario.aceitaTermos">
          Aceito os termos e condições
        </label>
      </div>

      <!-- Botão de envio -->
      <button type="submit" :disabled="!formulario.aceitaTermos">
        Enviar Formulário
      </button>
    </form>

    <!-- Preview dos dados -->
    <div v-if="formularioEnviado" class="preview">
      <h3>Dados Enviados:</h3>
      <pre>{{ JSON.stringify(formulario, null, 2) }}</pre>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FormHandling',
  data () {
    return {
      formulario: {
        nome: '',
        email: '',
        idade: null,
        mensagem: '',
        pais: '',
        interesses: [],
        nivel: '',
        aceitaTermos: false
      },
      formularioEnviado: false
    }
  },
  methods: {
    enviarFormulario () {
      console.log('Formulário enviado:', this.formulario)
      this.formularioEnviado = true

      // Simula envio
      setTimeout(() => {
        alert('Formulário enviado com sucesso!')
        this.formularioEnviado = false
      }, 3000)
    }
  }
}
</script>

<style scoped>
.form-handling {
  padding: 20px;
  border: 2px solid #16a085;
  margin: 10px;
  border-radius: 8px;
}
.form-group {
  margin: 15px 0;
}
label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}
input[type="text"],
input[type="email"],
input[type="number"],
textarea,
select {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  box-sizing: border-box;
}
input[type="checkbox"],
input[type="radio"] {
  margin-right: 5px;
}
.form-group label label {
  font-weight: normal;
  display: inline-block;
  margin-right: 15px;
}
button[type="submit"] {
  padding: 12px 24px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}
button[type="submit"]:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}
button[type="submit"]:hover:not(:disabled) {
  background-color: #35a372;
}
.preview {
  margin-top: 20px;
  padding: 15px;
  background-color: #f8f9fa;
  border-radius: 4px;
}
pre {
  background-color: #2c3e50;
  color: #42b983;
  padding: 15px;
  border-radius: 4px;
  overflow-x: auto;
}
</style>
