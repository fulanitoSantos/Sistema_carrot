<script setup lang="ts">
import { api } from "~/utils/api";

const archivo = ref<File | null>(null);
const cargando = ref(false);
const mensaje = ref("");

const seleccionarArchivo = (event: Event) => {
    const input = event.target as HTMLInputElement;
    if (input.files && input.files.length > 0) {
        archivo.value = input.files[0];
        mensaje.value = "";
    }
};

const cargarExcel = async () => {
    if (!archivo.value) {
        mensaje.value = "Debe seleccionar un archivo Excel (.xlsx)";
        return;
    }

    cargando.value = true;
    mensaje.value = "";

    try {
        const formData = new FormData();
        formData.append("file", archivo.value);

        // Endpoint se implementará en el backend
        await api("/alimentos/importar-excel", {
            method: "POST",
            body: formData,
        });

        mensaje.value = "Archivo Excel enviado correctamente";

        // limpiar
        archivo.value = null;
        (document.getElementById("excel-input") as HTMLInputElement).value = "";
    } catch (error: any) {
        mensaje.value =
            error?.data?.detail || "Error al cargar el archivo Excel";
    } finally {
        cargando.value = false;
    }
};
</script>

<template>
    <div class="max-w-4xl mx-auto bg-white p-6 rounded shadow">
        <h2 class="text-2xl font-bold mb-4">Cargar datos desde Excel</h2>

        <p class="text-sm text-gray-700 mb-6">
            Seleccione un archivo Excel (.xlsx) con la estructura definida para
            importar alimentos de forma masiva al sistema.
        </p>

        <!-- Selector de archivo -->
        <div class="mb-6">
            <label class="block text-sm font-medium mb-2">
                Archivo Excel
            </label>

            <input
                id="excel-input"
                type="file"
                accept=".xlsx"
                @change="seleccionarArchivo"
                class="block w-full text-sm text-gray-700 file:mr-4 file:py-2 file:px-4 file:rounded file:border-0 file:text-sm file:font-semibold file:bg-gray-100 file:text-gray-700 hover:file:bg-gray-200"
            />

            <p v-if="archivo" class="mt-2 text-sm text-gray-600">
                Archivo seleccionado:
                <span class="font-mono">{{ archivo.name }}</span>
            </p>
        </div>

        <!-- Acción -->
        <button
            @click="cargarExcel"
            :disabled="cargando"
            class="bg-primary text-white px-6 py-2 rounded hover:bg-blue-800 disabled:opacity-50"
        >
            {{ cargando ? "Cargando..." : "Cargar Excel" }}
        </button>

        <!-- Mensaje -->
        <p v-if="mensaje" class="mt-4 text-sm">
            {{ mensaje }}
        </p>
    </div>
</template>
