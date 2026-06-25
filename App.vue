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
color: #1f2937;
font-family: Inter, Arial, sans-serif;
}

.app {
width: 100%;
min-height: 100vh;
padding: clamp(16px, 3vw, 48px);
}

.layout {
display: grid;
grid-template-columns: minmax(0, 2fr) minmax(280px, 1fr);
align-items: stretch;
gap: clamp(16px, 2vw, 28px);
}

@media (max-width: 900px) {
.layout {
grid-template-columns: 1fr;
}
}

@media (max-width: 480px) {
.app {
padding: 12px;
}
}
</style>
