<template>
  <div id="app">
   <h1>Rick and Morty</h1>
   <FilterByStatus />
   <FilterByName />
   <ListCharacters />
  </div>
</template>

<script>
import ListCharacters from './components/ListCharacters.vue'
import FilterByName from './components/FilterByName.vue'
import FilterByStatus from './components/FilterByStatus.vue'

export default {
  name: 'App',
  components: {
    ListCharacters,
    FilterByStatus,
    FilterByName
  }
}
</script>

<style lang="scss">
:root {
  --color-alive: #55cc44;
  --color-dead: #d63d2e;
  --color-default: #9e9e9e;
}
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
body {
  font-family: 'Roboto', sans-serif;
  background-color: #f5f5f5;
}
#app {
  text-align: center;
  h1 {
    margin: 1rem 0;
  }
} 
img {
  width: 100%;
  height: auto;
} 
h1 {
  font-size: 2rem;
  color: #333;
}
</style>
