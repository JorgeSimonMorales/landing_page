<template>
  <div class="card">
    <img :src="imagen" alt="imagen tarjeta" />
    <h2>{{ titulo }}</h2>
    <p>{{ descripcion }}</p>
  </div>
</template>

<script>
export default {
  name: "Card",
  props: {
    titulo: String,
    descripcion: String,
    imagen: String,
  },
};
</script>

<style>
.card {
  border: 1px solid #ccc;
  padding: 15px;
  width: 250px;
  text-align: center;
  border-radius: 8px;
  background-color: #f9f9f9;
}
.card img {
  width: 100%;
  border-radius: 6px;
}
</style>
