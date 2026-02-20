<script setup>
// Déclaration de la props qui contient les informations d'un animal
const props = defineProps({
  animalInfos: Object
})
</script>

<template>
  <div class="card">
    <div>
      <h2>{{ animalInfos.name }}</h2>
      <p><span>Espèce</span> : {{ animalInfos.species }}</p>
      <p><span>Age</span> : {{ animalInfos.age }}</p>
    </div>

    <p class="description">{{ animalInfos.description }}</p>
  </div>
</template>

<style scoped>
.card {
  background-color: rgb(244, 246, 247);
  padding: 15px;
  border-radius: 5px;
  width: calc((100% - 15px) / 2);
  display: flex;
  gap: 10px;
}
div {
  width: 150px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}
.description {
  flex: 1;
}
span {
  text-decoration: underline;
  color: gray;
}
.card p {
  color: rgb(9, 77, 101);
}
</style>
