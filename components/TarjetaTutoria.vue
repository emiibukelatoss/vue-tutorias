<template>
<article
class="tarjeta"
:class="{ resuelta: tutoria.resuelta, alta: tutoria.prioridad === 'Alta' }"
>
<div class="superior">
<h3>{{ tutoria.estudiante }}</h3>
<span>{{ tutoria.curso }}</span>
</div>
<p>{{ tutoria.motivo }}</p>
<p>
<strong>Prioridad:</strong> {{ tutoria.prioridad }}
</p>
<p>
<strong>Estado:</strong>
<span v-if="tutoria.resuelta">Resuelta</span>
<span v-else>Pendiente</span>

</p>
<div class="acciones">
<button @click="$emit('cambiar-estado', tutoria.id)">
{{ tutoria.resuelta ? 'Marcar pendiente' : 'Marcar resuelta' }}
</button>
<button class="eliminar" @click="$emit('eliminar-tutoria', tutoria.id)">
Eliminar
</button>
</div>
</article>
</template>
<script>
export default {
name: 'TarjetaTutoria',
props: {
tutoria: {
type: Object,
required: true
}
},
emits: ['cambiar-estado', 'eliminar-tutoria']
}
</script>
<style scoped>
.tarjeta {
background: white;
height: 100%;
padding: 18px;
border-radius: 16px;
border-left: 6px solid #9ca3af;
box-shadow: 0 4px 12px rgba(0, 0, 0, 0.07);
display: flex;
flex-direction: column;
}
.tarjeta.alta {
border-left-color: #dc2626;
}
.tarjeta.resuelta {
opacity: 0.7;
background: #f3f4f6;
}

.superior {
display: flex;
justify-content: space-between;
align-items: flex-start;
gap: 12px;
}
.superior h3 {
margin: 0;
}
.superior span {
font-weight: bold;
color: #2563eb;
}
.acciones {
display: flex;
flex-wrap: wrap;
gap: 10px;
margin-top: auto;
padding-top: 12px;
}
button {
flex: 1 1 150px;
padding: 8px 10px;
border: none;
border-radius: 8px;
background: #16a34a;
color: white;
cursor: pointer;
font: inherit;
font-weight: 600;
}
.eliminar {
background: #dc2626;
}

@media (max-width: 480px) {
.superior {
flex-direction: column;
gap: 4px;
}

.acciones {
flex-direction: column;
}

button {
width: 100%;
flex-basis: auto;
}
}
</style>
