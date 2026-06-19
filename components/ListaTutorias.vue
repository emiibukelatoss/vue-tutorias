<template>
<section class="lista">
<h2>Tutorías cargadas</h2>
<p v-if="tutorias.length === 0" class="vacio">

Todavía no hay tutorías cargadas.
</p>
<div v-else class="grilla">
<TarjetaTutoria
v-for="tutoria in tutorias"
:key="tutoria.id"
:tutoria="tutoria"
@cambiar-estado="$emit('cambiar-estado', $event)"
@eliminar-tutoria="$emit('eliminar-tutoria', $event)"
/>
</div>
</section>
</template>
<script>
import TarjetaTutoria from './TarjetaTutoria.vue'
export default {
name: 'ListaTutorias',
components: {
TarjetaTutoria
},
props: {
tutorias: {
type: Array,
required: true
}
},
emits: ['cambiar-estado', 'eliminar-tutoria']
}
</script>
<style scoped>
.lista {
margin-top: 24px;
}
.grilla {
display: grid;
grid-template-columns: 1fr;
gap: 16px;
}

.vacio {
color: #6b7280;
background: #f9fafb;
padding: 16px;
border-radius: 12px;
}
</style>