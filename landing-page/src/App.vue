<template>
  <div id="app">
    <NavBar />
    <h1>Bienvenido a mi Landing Page</h1>
    <div class="card-container">
      <Card
        v-for="(item, index) in data"
        :key="index"
        :titulo="item.titulo"
        :descripcion="item.descripcion"
        :imagen="item.imagen"
      />
    </div>
  </div>
</template>

<script>
import NavBar from "./components/NavBar.vue";
import Card from "./components/Card.vue";
import data from "./data.json";

export default {
  name: "App",
  components: { NavBar, Card },
  data() {
    return {
      data: data,
    };
  },
};
</script>

<style>
.card-container {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 30px;
}
</style>
