<template>
<main class="app">
<EncabezadoTutorias />

<section class="layout">
<FormularioTutoria @agregar-tutoria="agregarTutoria" />

<ResumenTutorias :tutorias="tutorias" />
</section>

<ListaTutorias
:tutorias="tutorias"
@cambiar-estado="cambiarEstado"
@eliminar-tutoria="eliminarTutoria"
/>
</main>
</template>

<script>
import EncabezadoTutorias from './components/EncabezadoTutorias.vue'
import FormularioTutoria from './components/FormularioTutoria.vue'
import ListaTutorias from './components/ListaTutorias.vue'
import ResumenTutorias from './components/ResumenTutorias.vue'
export default {
name: 'App',

components: {
EncabezadoTutorias,
FormularioTutoria,
ListaTutorias,
ResumenTutorias
},

data() {
return {
tutorias: [
{
id: 1,
estudiante: 'Ana Pérez',
curso: '5° año',
motivo: 'Necesita reforzar conceptos de Vue.',
prioridad: 'Normal',
resuelta: false
},
{
id: 2,
estudiante: 'Mateo Gómez',
curso: '6° año',
motivo: 'Debe completar actividades pendientes.',
prioridad: 'Alta',
resuelta: false
}
]
}
},

methods: {
agregarTutoria(nuevaTutoria) {
this.tutorias.push({
id: Date.now(),
...nuevaTutoria,
resuelta: false
})
},

cambiarEstado(id) {
const tutoria = this.tutorias.find(tutoria => tutoria.id === id)
if (tutoria) {
tutoria.resuelta = !tutoria.resuelta
}
},
eliminarTutoria(id) {
this.tutorias = this.tutorias.filter(
tutoria => tutoria.id !== id
)
}
}
}
</script>

<style>
body {
margin: 0;
background: #f3f4f6;
font-family: Arial, sans-serif;
}

.app {
max-width: 1000px;
margin: 0 auto;
padding: 32px;
}

.layout {
display: grid;
grid-template-columns: 2fr 1fr;
gap: 20px;
}

@media (max-width: 800px) {
.layout {
grid-template-columns: 1fr;
}
}
</style>