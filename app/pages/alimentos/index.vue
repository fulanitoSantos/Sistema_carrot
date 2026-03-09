<script setup lang="ts">
import { api } from "~/utils/api";

interface Alimento {
  codigo: string;
  nombre: string;
  grupo: string;
  subgrupo: string;
}

const alimentos = ref<Alimento[]>([]);
const cargando = ref(false);

const cargarAlimentos = async () => {
  cargando.value = true;
  alimentos.value = await api("/alimentos");
  cargando.value = false;
};

const eliminar = async (codigo: string) => {
  if (!confirm("¿Eliminar este alimento?")) return;

  await api(`/alimentos/codigo/${codigo}`, {
    method: "DELETE",
  });

  cargarAlimentos();
};

onMounted(cargarAlimentos);
</script>

<template>
  <div class="max-w-6xl mx-auto">
    <h2 class="text-xl font-bold mb-4">Alimentos registrados</h2>

    <table
      class="w-full text-sm border border-gray-300 dark:border-gray-700 rounded-lg overflow-hidden"
    >
      <thead
        class="bg-gray-200 dark:bg-gray-700 text-gray-900 dark:text-gray-100"
      >
        <tr>
          <th
            class="border border-gray-300 dark:border-gray-600 px-3 py-2 font-semibold text-left"
          >
            Código
          </th>
          <th
            class="border border-gray-300 dark:border-gray-600 px-3 py-2 font-semibold text-left"
          >
            Nombre
          </th>
          <th
            class="border border-gray-300 dark:border-gray-600 px-3 py-2 font-semibold text-left"
          >
            Grupo
          </th>
          <th
            class="border border-gray-300 dark:border-gray-600 px-3 py-2 font-semibold text-left"
          >
            Subgrupo
          </th>
          <th
            class="border border-gray-300 dark:border-gray-600 px-3 py-2 font-semibold text-center"
          >
            Acciones
          </th>
        </tr>
      </thead>

      <tbody>
        <tr
          v-for="a in alimentos"
          :key="a.codigo"
          class="odd:bg-white even:bg-gray-50 dark:odd:bg-gray-800 dark:even:bg-gray-900"
        >
          <td
            class="border border-gray-300 dark:border-gray-700 px-3 py-2 font-mono text-gray-900 dark:text-gray-100"
          >
            {{ a.codigo }}
          </td>
          <td
            class="border border-gray-300 dark:border-gray-700 px-3 py-2 text-gray-800 dark:text-gray-200"
          >
            {{ a.nombre }}
          </td>
          <td
            class="border border-gray-300 dark:border-gray-700 px-3 py-2 text-gray-800 dark:text-gray-200"
          >
            {{ a.grupo }}
          </td>
          <td
            class="border border-gray-300 dark:border-gray-700 px-3 py-2 text-gray-800 dark:text-gray-200"
          >
            {{ a.subgrupo }}
          </td>
          <td
            class="border border-gray-300 dark:border-gray-700 px-3 py-2 text-gray-800 dark:text-gray-200 text-center"
          >
            <button
              @click="eliminar(a.codigo)"
              class="text-red-600 dark:text-red-400 hover:text-red-800 dark:hover:text-red-300 font-semibold"
            >
              Eliminar
            </button>
          </td>
        </tr>
      </tbody>
    </table>

    <p
      v-if="cargando"
      class="mt-4 text-sm text-gray-600 dark:text-gray-400 italic"
    >
      Cargando...
    </p>
  </div>
</template>
