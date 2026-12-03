<template>
  <section >
    <div class="characters">
        <div class="characters__item" v-for="character in characters" :key="character.id">
            <CardCharacter :character="character" />
        </div>
    </div>
  </section>
</template>

<script>
import { onMounted, computed } from 'vue'
import CardCharacter from './CardCharacter.vue';
import { useStore } from 'vuex'
export default {
  components: { CardCharacter },
  setup() {
    const store = useStore()
    const characters = computed(() => {
        return store.state.charactersFilter
    })
    onMounted(() => {
      store.dispatch('getCharacters')
    })

    return {
      characters
  }
}
}
</script>

<style> 
.characters {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
}
</style>