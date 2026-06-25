<template>
<section class="formulario">
<h2>Nueva tutoría</h2>
<form @submit.prevent="enviarFormulario">
<label for="estudiante">Estudiante</label>
<input
id="estudiante"
v-model="estudiante"
type="text"
placeholder="Nombre del estudiante"
/>

<label for="curso">Curso</label>
<select id="curso" v-model="curso">
<option disabled value="">Seleccionar curso</option>
<option>4° año</option>
<option>5° año</option>
<option>6° año</option>
</select>
<label for="motivo">Motivo</label>
<textarea
id="motivo"
v-model="motivo"
placeholder="Escribí el motivo de la tutoría"
></textarea>
<label for="prioridad">Prioridad</label>
<select id="prioridad" v-model="prioridad">
<option>Normal</option>
<option>Alta</option>
</select>
<button type="submit">Agregar tutoría</button>
<p v-if="error" class="error">{{ error }}</p>
</form>
</section>
</template>
<script>
export default {
name: 'FormularioTutoria',
emits: ['agregar-tutoria'],
data() {
return {
estudiante: '',
curso: '',
motivo: '',
prioridad: 'Normal',
error: ''
}
},
methods: {
enviarFormulario() {
if (
this.estudiante.trim() === '' ||

this.curso === '' ||
this.motivo.trim() === ''
) {
this.error = 'Completá todos los campos antes de agregar la tutoría.'
return
}
this.$emit('agregar-tutoria', {
estudiante: this.estudiante.trim(),
curso: this.curso,
motivo: this.motivo.trim(),
prioridad: this.prioridad
})
this.estudiante = ''
this.curso = ''
this.motivo = ''
this.prioridad = 'Normal'
this.error = ''
}
}
}
</script>
<style scoped>
.formulario {
background: white;
height: 100%;
padding: clamp(18px, 2.5vw, 28px);
border-radius: 16px;
box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}
.formulario h2 {
margin-bottom: 16px;
}
form {
display: flex;
flex-direction: column;
gap: 10px;
}
label {
font-weight: 600;
}
input,
select,
textarea {
width: 100%;
padding: 12px;
border: 1px solid #d1d5db;
border-radius: 8px;
font: inherit;
background: white;
color: #1f2937;
}

textarea {
min-height: 80px;
resize: vertical;
}
button {
margin-top: 10px;
padding: 12px;
border: none;
border-radius: 8px;
background: #2563eb;
color: white;
cursor: pointer;
font: inherit;
font-weight: 600;
transition: background-color 0.2s, transform 0.2s;
}
button:hover {
background: #1d4ed8;
}
button:active {
transform: translateY(1px);
}
.error {
color: #b91c1c;
font-weight: bold;
}
</style>
