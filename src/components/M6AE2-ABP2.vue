<template>
    <h1>Componente M6AE2-ABP2</h1>
    <ul>
        <li v-for="(personajes, index) in pokemon" :key="index">
            {{ personajes.nombre }} - {{ personajes.descripcion }}
        </li>
    </ul>
</template>

<script setup>
import { ref, onMounted } from 'vue';
const pokemon = ref([]);


onMounted(async () => {
    const response = await fetch('./pokemon.json');
    const data = await response.json();
    pokemon.value = data[0].personajes;
    return {
        pokemon
    };
});

      
</script>