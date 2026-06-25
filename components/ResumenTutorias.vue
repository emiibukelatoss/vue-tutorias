<template>
  <section class="resumen">
    <h2>Resumen</h2>

    <div class="datos">
      <p>
        <strong>{{ total }}</strong>
        Total
      </p>

      <p>
        <strong>{{ pendientes }}</strong>
        Pendientes
      </p>

      <p>
        <strong>{{ resueltas }}</strong>
        Resueltas
      </p>

      <p>
        <strong>{{ prioridadAlta }}</strong>
        Alta prioridad
      </p>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ResumenTutorias',

  props: {
    tutorias: {
      type: Array,
      required: true
    }
  },

  computed: {
    total() {
      return this.tutorias.length
    },

    pendientes() {
      return this.tutorias.filter(tutoria => !tutoria.resuelta).length
    },

    resueltas() {
      return this.tutorias.filter(tutoria => tutoria.resuelta).length
    },

    prioridadAlta() {
      return this.tutorias.filter(
        tutoria => tutoria.prioridad === 'Alta'
      ).length
    }
  }
}
</script>

<style scoped>
.resumen {
  background: #eef2ff;
  height: 100%;
  padding: clamp(18px, 2.5vw, 28px);
  border-radius: 16px;
}

.resumen h2 {
  margin-bottom: 16px;
}

.datos {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

p {
  background: white;
  padding: 12px;
  border-radius: 12px;
  margin: 0;
  text-align: center;
}

strong {
  display: block;
  font-size: 28px;
  color: #2563eb;
}

@media (min-width: 901px) and (max-width: 1120px) {
  .datos {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 380px) {
  .datos {
    grid-template-columns: 1fr;
  }
}
</style>
