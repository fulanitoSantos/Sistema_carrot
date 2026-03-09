<template>
  <div class="container">
    <h1>Análisis guardados</h1>

    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Nombre</th>
          <th>Fecha</th>
          <th>Abrir</th>
          <th>Eliminar</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="a in analisis" :key="a.id">
          <td>{{ a.id }}</td>
          <td>{{ a.nombre }}</td>
          <td>{{ a.fecha }}</td>

          <td>
            <button @click="abrirAnalisis(a.id)">Abrir</button>
          </td>

          <td>
            <button class="delete" @click="eliminarAnalisis(a.id)">
              Eliminar
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
const analisis = ref([]);

async function cargarAnalisis() {
  const res = await fetch("http://localhost:8000/analisis_quimico");

  analisis.value = await res.json();
}

function abrirAnalisis(id) {
  navigateTo(`/analisis_quimico/${id}`);
}

async function eliminarAnalisis(id) {
  const confirmar = confirm("¿Eliminar este análisis?");

  if (!confirmar) return;

  await fetch(`http://localhost:8000/analisis_quimico/${id}`, {
    method: "DELETE",
  });

  cargarAnalisis();
}

onMounted(() => {
  cargarAnalisis();
});
</script>

<style>
.container {
  padding: 40px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  padding: 10px;
  border: 1px solid #ccc;
  text-align: center;
}

button {
  padding: 6px 12px;
  cursor: pointer;
}

.delete {
  background: #d9534f;
  color: white;
  border: none;
}

.delete:hover {
  background: #c9302c;
}
</style>
