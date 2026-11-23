<script setup>
import { ref } from 'vue'
const greeting = ref('Novo opažanje')
</script>

<template>
  <q-page class="q-pa-md">
    <h1 class="text-h5">Novo opažanje</h1>
    <p>Ovdje će se unositi novo opažanje.</p>
  </q-page>
</template>


<style>
.greeting {
  color: red;
  font-weight: bold;
}
</style>