<template>
<header class="encabezado">
<h1>Sistema de Tutorías</h1>
<p>Registro inicial de estudiantes que necesitan acompañamiento</p>
</header>

</template>
<script>
export default {
name: 'EncabezadoTutorias'
}
</script>
<style scoped>
.encabezado {
background: #1f2937;
color: white;
padding: clamp(24px, 4vw, 48px);
border-radius: 16px;
margin-bottom: clamp(16px, 2vw, 28px);
text-align: center;
}
.encabezado h1 {
margin: 0;
font-size: clamp(1.8rem, 4vw, 3rem);
line-height: 1.1;
}
.encabezado p {
max-width: 720px;
margin: 12px auto 0;
color: #d1d5db;
font-size: clamp(0.95rem, 1.5vw, 1.1rem);
}
</style>
