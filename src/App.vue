<script setup>
  import {computed, ref} from 'vue'
  const persona = "VUE Dinámico";
  
  const increment = () => {
    console.log('aumentar contador');
    contador.value++;
    console.log(contador.value)
  }

  const decrement = () => {
    console.log('disminuir contador');
    contador.value--;
    console.log(contador.value)
  }

  const reset = () => {
    console.log('reiniciar contador');
    contador.value = 0;
    arrayFavoritos.value = [];
    console.log(contador.value)
  }

  const add = () => {
    arrayFavoritos.value.push(contador.value)
  }

  const contador = ref(0);

  const arrayFavoritos = ref([]);

  const classCounter = computed(() => {
    if (contador.value >=0 && contador.value < 16) {
      return 'horrible';
    } else if (contador.value >= 16 && contador.value < 30) {
      return 'pobre';
    } else if (contador.value >= 30 && contador.value < 40) {
      return 'debil';
    } else if (contador.value >= 40 && contador.value < 50) {
      return 'decente';
    } else if (contador.value >= 50 && contador.value < 60) {
      return 'bueno';
    } else if (contador.value >= 60 && contador.value < 70) {
      return 'excelente';
    } else if (contador.value >= 70 && contador.value < 80) {
      return 'soberbio';
    } else if (contador.value >= 80 && contador.value < 90) {
      return 'brillante';
    } else {
      return 'impresionante'
    }
  })

  const esDisabled = computed(() => {
    const numSearch = arrayFavoritos.value.find(num => num === contador.value);
   
    return numSearch || numSearch === 0;
  })

</script>

<template>
  <div class="container text-center">
    <h1>Hola {{ persona}}</h1>
    <h2 :class="classCounter">{{ contador }}</h2>
    <div class="btn-group">
      <button @click="increment()" class="btn btn-success">Aumentar</button>
      <button @click="decrement()" class="btn btn-danger">Disminuir</button> 
      <button @click="reset()" class="btn btn-secondary">Reset</button>
      <button @click="add()" class="btn btn-primary" :disabled="esDisabled">Add</button>
    </div>
    
    <ul class="list-group">
      <li class="list-group-item" v-for="(num, index) in arrayFavoritos" :key="index">
        {{ num }}
      </li>
    </ul>
  </div>
  

</template>

<style>
  .horrible {
    color: red;
  }

  .pobre {
    color: rgba(255, 255, 0);
  }

  .debil {
    color: cadetblue;
  }

  .decente {
    color: black;
  }

  .bueno {
    color: green;
  }

  .excelente {
    color: lightskyblue;
  }

  .soberbio {
    color: palevioletred;
  }

  .brillante {
    color: orange;
  }

  .impresionante {
    color: peru;
  }

</style>