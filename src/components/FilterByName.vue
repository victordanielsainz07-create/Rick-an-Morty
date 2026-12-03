<template>
  <div class="search">
    <input type="text" placeholder="Search by name" 
     v-model="name"
     @keyup="filter()"
     
     />
  </div>
</template>

<script>
import { useStore } from 'vuex'
import {ref} from 'vue'
export default {
  setup() {
    const store = useStore()
    const name = ref('')
    const filter = () => {
      store.dispatch('filterByName', name.value)
    }
    return {
      name,
      filter
    }
  }
}
</script>

<style lang="scss">
.search {
    display: flex;
    justify-content: center;
    margin-bottom: 1rem;
    input {
        padding: 0.5rem 1rem;
        border-radius: 5px;
        border: 1px solid #e0e0e0;
        width: 300px;
        transition: all 0.3s ease-in-out;
        &:focus {
            outline: none;
            border-color: #9e9e9e;
        }
    }
}
</style>
