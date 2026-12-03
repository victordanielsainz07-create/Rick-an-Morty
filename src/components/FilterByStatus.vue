<template>
  <div class="filter">
    <div class="item" @click="filter('')">
        All
    </div>
    <div class="item" @click="filter('Alive')">
        Alive
    </div>
    <div class="item" @click="filter('Dead')">
        Dead
    </div>
    <div class="item" @click="filter('Unknown')">
        Unknown
    </div>
    
  </div>
</template>

<script>
import { useStore } from 'vuex'
export default {
  setup() {
    const store = useStore()

    const filter = ((status) => {
      store.dispatch('filterByStatus', status)
    })
    return {
      filter
    }
  }
}
</script>

<style lang="scss">
.filter {
    display: flex;
    justify-content: center;
    gap: 1rem;
    margin-bottom: 1rem;
    .item {
        padding: 0.5rem 1rem;
        border-radius: 5px;
        background-color: #f5f5f5;
        cursor: pointer;
        transition: all 0.3s ease-in-out;
        &:hover {
            background-color: #e0e0e0;
        }
    }
}
</style>
