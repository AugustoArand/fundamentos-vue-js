<template>
  <div id="app">
    <h1>📚 Exemplos de Recursos do Vue.js</h1>

    <!-- Você pode mostrar todos os componentes ou comentar os que não quer ver -->
    <DataBinding />
    <EventHandling />
    <ConditionalRendering />
    <ListRendering />
    <ComputedProperties />
    <ClassAndStyleBinding />
    <WatchersExample />
    <FormHandling />
    <LifecycleHooks />
  </div>
</template>

<script>
// Importando os componentes
import DataBinding from './components/DataBinding.vue'
import EventHandling from './components/EventHandling.vue'
import ConditionalRendering from './components/ConditionalRendering.vue'
import ListRendering from './components/ListRendering.vue'
import ComputedProperties from './components/ComputedProperties.vue'
import ClassAndStyleBinding from './components/ClassAndStyleBinding.vue'
import WatchersExample from './components/WatchersExample.vue'
import FormHandling from './components/FormHandling.vue'
import LifecycleHooks from './components/LifecycleHooks.vue'

export default {
  name: 'App',
  components: {
    // Registrando os componentes
    DataBinding,
    EventHandling,
    ConditionalRendering,
    ListRendering,
    ComputedProperties,
    ClassAndStyleBinding,
    WatchersExample,
    FormHandling,
    LifecycleHooks
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

h1 {
  text-align: center;
  color: #42b983;
  margin-bottom: 30px;
}
</style>
