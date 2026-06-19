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
padding: 18px;
border-radius: 16px;
border-left: 6px solid #9ca3af;
box-shadow: 0 4px 12px rgba(0, 0, 0, 0.07);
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
gap: 10px;
margin-top: 12px;
}
button {
padding: 8px 10px;
border: none;
border-radius: 8px;
background: #16a34a;
color: white;
cursor: pointer;
}
.eliminar {
background: #dc2626;
}
</style>