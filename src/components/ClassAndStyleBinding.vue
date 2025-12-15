<template>
  <div class="class-style-binding">
    <h2>Class & Style Binding (Vinculação de Classes e Estilos)</h2>

    <!-- Binding de classes com objeto -->
    <div>
      <p :class="{ ativo: isAtivo, erro: temErro }">
        Texto com classes dinâmicas
      </p>
      <button @click="isAtivo = !isAtivo">Toggle Ativo</button>
      <button @click="temErro = !temErro">Toggle Erro</button>
    </div>

    <!-- Binding de classes com array -->
    <div>
      <p :class="[classeBase, classeDinamica]">
        Texto com array de classes
      </p>
      <button @click="alternarTema">Alternar Tema</button>
    </div>

    <!-- Binding de estilos inline com objeto -->
    <div>
      <p :style="{ color: cor, fontSize: tamanho + 'px' }">
        Texto com estilo dinâmico
      </p>
      <input type="color" v-model="cor">
      <input type="range" v-model="tamanho" min="12" max="48">
      <span>{{ tamanho }}px</span>
    </div>

    <!-- Binding de estilos com objeto reativo -->
    <div>
      <div :style="estiloBox" class="box">
        Caixa estilizada
      </div>
      <button @click="mudarEstiloBox">Mudar Estilo</button>
    </div>

    <!-- Exemplo prático: botões -->
    <div>
      <button
        v-for="botao in botoes"
        :key="botao.id"
        :class="{ selecionado: botao.id === botaoSelecionado }"
        @click="botaoSelecionado = botao.id"
      >
        {{ botao.texto }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ClassAndStyleBinding',
  data () {
    return {
      isAtivo: true,
      temErro: false,
      classeBase: 'texto',
      classeDinamica: 'tema-claro',
      cor: '#42b983',
      tamanho: 16,
      estiloBox: {
        backgroundColor: '#3498db',
        width: '200px',
        height: '100px',
        borderRadius: '8px'
      },
      botoes: [
        { id: 1, texto: 'Opção 1' },
        { id: 2, texto: 'Opção 2' },
        { id: 3, texto: 'Opção 3' }
      ],
      botaoSelecionado: 1
    }
  },
  methods: {
    alternarTema () {
      this.classeDinamica = this.classeDinamica === 'tema-claro'
        ? 'tema-escuro'
        : 'tema-claro'
    },
    mudarEstiloBox () {
      const cores = ['#3498db', '#e74c3c', '#2ecc71', '#f39c12']
      const corAleatoria = cores[Math.floor(Math.random() * cores.length)]
      this.estiloBox.backgroundColor = corAleatoria
    }
  }
}
</script>

<style scoped>
.class-style-binding {
  padding: 20px;
  border: 2px solid #1abc9c;
  margin: 10px;
  border-radius: 8px;
}
.ativo {
  font-weight: bold;
  color: green;
}
.erro {
  background-color: #ffebee;
  border: 1px solid red;
  padding: 5px;
}
.texto {
  padding: 8px;
  margin: 5px 0;
}
.tema-claro {
  background-color: #ffffff;
  color: #000000;
}
.tema-escuro {
  background-color: #2c3e50;
  color: #ecf0f1;
}
.box {
  margin: 10px 0;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: bold;
}
button {
  margin: 5px;
  padding: 10px 15px;
  cursor: pointer;
  border: 2px solid #ddd;
  background-color: white;
  border-radius: 4px;
}
button.selecionado {
  background-color: #42b983;
  color: white;
  border-color: #42b983;
}
input[type="color"] {
  margin: 0 10px;
  cursor: pointer;
}
input[type="range"] {
  margin: 0 10px;
}
</style>
