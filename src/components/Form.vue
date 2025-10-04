<script setup>
import { ref } from 'vue'

const estudios = ref('')
const dia = ref('')                

const opcionesEstudios = [
  { id: 'primarios', label: 'Primarios', value: 'primarios' },
  { id: 'secundarios', label: 'Secundarios', value: 'secundarios' },
  { id: 'terciarios', label: 'Terciarios', value: 'terciarios' },
  { id: 'universitarios', label: 'Universitarios', value: 'universitarios' } 
]

const diasSemana = ['Lunes','Martes','Miércoles','Jueves','Viernes','Sábado','Domingo']
</script>

<template>
  <form class="form">
    <div class="estudios-container">
      <h2>¿Cuál es tu nivel de estudios?</h2>

      <div class="radios">
        <label v-for="op in opcionesEstudios" :key="op.id">
          <input
            type="radio"
            :id="op.id"
            name="estudios"
            :value="op.value"
            v-model="estudios"
          />
          {{ op.label }}
        </label>
      </div>

      <p class="salida">
        Seleccionado: <strong>{{ estudios }}</strong>
      </p>
    </div>

    <div class="diasSemanas-container">
      <label for="diasSemanas">Elige un día</label>
      <select id="diasSemanas" v-model="dia">
        <option value="" disabled>Selecciona un día</option>
        <option v-for="d in diasSemana" :key="d" :value="d.toLowerCase()">
          {{ d }}
        </option>
      </select>

      <p class="salida" v-if="dia">
        Día seleccionado: <strong>{{ dia }}</strong>
      </p>
    </div>
  </form>
</template>

<style scoped>

</style>