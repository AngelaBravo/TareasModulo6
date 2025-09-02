<template>
    <h1>Componente M6AE2-ABP2</h1>
    <ul>
        <li v-for="(personajes, index) in pokemon" :key="index">
            <figure>
                <p>{{ personajes.nombre }}</p>
                <img :src="personajes.imagen" :alt="personajes.nombre" />
            </figure>
        </li>
    </ul>
</template>

<script setup>
import { ref, onMounted } from 'vue';
const pokemon = ref([]);

onMounted(async () => {
  // URL Con 20 pokemones y la url 
  const response = await fetch('https://pokeapi.co/api/v2/pokemon?limit=20&offset=0');
  const data = await response.json();

  // Para cada pokémon, consultamos su URL para obtener la imagen
  const pokemones = await Promise.all(
    data.results.map(async (p) => {
      const res = await fetch(p.url);
      const detalle = await res.json();
      return {
        nombre: detalle.name,
        imagen: detalle.sprites.other.dream_world.front_default
      };
    })
  );

  pokemon.value = pokemones;
});

</script>

<style>
figure {
  display: inline-block;
  margin: 12px;
  text-align: center;
  border: 3px solid crimson;
  border-radius: 8px;
  box-shadow: 20px 20px 30px rgba(238, 217, 29, 0.2);
  padding: 16px;  
  width: 85%;
}

li{
    width: 20%;
}

img {
  max-width: 100px;
  max-height: 100px;
}

ul{
    list-style-type: none;
    padding: 0;
    display: flex;
    flex-wrap: wrap; 
}
</style>