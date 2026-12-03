<template>
  <section >
    <div class="character">
        <img :src="character.image" :alt="character.name" />
        <div class="character__info">
            <h3>{{ character.name }}</h3>
            <div class="status">
                <span
                :class="
                character.status == 'Alive' ? 'alive':
                character.status == 'Dead' ? 'dead':
                'default'
                "
                ></span>
                <span>{{ character.status }} - {{ character.species }}</span>
            </div>
            <div class="origin">
                <span>Origin:
                    {{ character.origin.name }}
                </span>
            </div>
            <div class="location">
                Location:
                    {{ character.location.name }}
            </div>
        </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'CardCharacter',
  props: [
    'character'
  ]
}
</script>

<style lang="scss">
.character {
  width: 250px;
  background: #fff;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.15);
  text-align: left;
  &__info {
    padding: 0.75rem;
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
    font-size: 0.9rem;
  }
}
.status {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  .alive, .dead, .default {
    width: 10px;
    height: 10px;
    border-radius: 50%;
  }
  .alive { background: var(--color-alive); }
  .dead { background: var(--color-dead); }
  .default { background: var(--color-default); }
}
</style>
