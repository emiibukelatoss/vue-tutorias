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
margin-top: clamp(20px, 3vw, 36px);
}
.lista h2 {
margin-bottom: 16px;
}
.grilla {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(min(100%, 340px), 1fr));
align-items: stretch;
gap: clamp(14px, 2vw, 22px);
}

.vacio {
color: #6b7280;
background: #f9fafb;
padding: 16px;
border-radius: 12px;
}
</style>
