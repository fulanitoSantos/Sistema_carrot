<script setup>
useHead({
  meta: [{ name: "viewport", content: "width=device-width, initial-scale=1" }],
  link: [{ rel: "icon", href: "/favicon.ico" }],
  htmlAttrs: {
    lang: "en",
  },
});

const title = "Sistema_centralizado";
const description =
  "Sistema informático portable para gestión nutricional y cálculo de costos.";

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
});
import { ref } from "vue";
import { api } from "~/utils/api";

const mostrarModalAnalisis = ref(false);
const nombreAnalisis = ref("");
const creandoAnalisis = ref(false);

const abrirModalAnalisis = () => {
  nombreAnalisis.value = "";
  mostrarModalAnalisis.value = true;
};

const crearAnalisis = async () => {
  if (!nombreAnalisis.value.trim()) return;

  creandoAnalisis.value = true;

  try {
    const res = await api("/analisis", {
      method: "POST",
      body: {
        nombre_analisis: nombreAnalisis.value.trim(),
      },
    });

    mostrarModalAnalisis.value = false;

    window.open(`/analisis_quimico/${res.id}`, "_blank", "noopener");
  } catch (e) {
    alert("Error al crear el análisis");
  } finally {
    creandoAnalisis.value = false;
  }
};
</script>

<template>
  <UApp>
    <UHeader
      class="bg-white dark:bg-gray-800 border-b border-gray-300 dark:border-gray-700 text-gray-900 dark:text-gray-100"
    >
      <template #left>
        <!-- LOGO -->
        <NuxtLink to="/" class="flex items-center gap-3 mr-6">
          <img src="/carrot.svg" alt="CARROT" class="h-17 w-auto" />
        </NuxtLink>

        <!-- NAVEGACIÓN -->
        <nav class="flex items-center gap-6 text-sm font-medium">
          <NuxtLink
            to="/alimentos"
            class="text-gray-800 dark:text-gray-200 hover:text-primary"
          >
            Alimentos
          </NuxtLink>

          <button
            @click="abrirModalAnalisis"
            class="hover:text-primary text-sm font-medium"
          >
            Análisis químico
          </button>
          <NuxtLink
            to="/analisis_gaurdados"
            class="text-gray-800 dark:text-gray-200 hover:text-primary"
          >
            analisis_guardados
          </NuxtLink>

          <NuxtLink
            to="/alimentos/nuevo"
            class="text-gray-800 dark:text-gray-200 hover:text-primary"
          >
            Añadir alimento
          </NuxtLink>

          <NuxtLink
            to="/alimentos/cargar_excel"
            class="text-gray-800 dark:text-gray-200 hover:text-primary"
          >
            Cargar Excel
          </NuxtLink>
        </nav>
      </template>

      <template #right>
        <UColorModeButton />
        <UButton
          to="https://wa.link/o8owi0"
          target="_blank"
          icon="i-simple-icons-whatsapp"
          aria-label="Whattsapp"
          color="neutral"
          variant="ghost"
        />
      </template>
    </UHeader>

    <UMain
      class="bg-gray-100 dark:bg-gray-900 min-h-[calc(100vh-var(--ui-header-height))]"
    >
      <div class="max-w-full mx-auto px-1 py-2">
        <div
          class="bg-white dark:bg-gray-800 border border-gray-300 dark:border-gray-700 rounded-md shadow-sm text-gray-900 dark:text-gray-100 p-3"
        >
          <NuxtPage />
        </div>
      </div>
    </UMain>

    <USeparator />

    <UFooter
      class="bg-white dark:bg-gray-800 border-t border-gray-300 dark:border-gray-700 text-gray-700 dark:text-gray-300"
    >
      <template #left>
        <p class="text-sm text-gray-700">
          © {{ new Date().getFullYear() }} Coca Malvados y Asociados
        </p>
      </template>
    </UFooter>
    <UModal v-model:open="mostrarModalAnalisis" prevent-close>
      <template #content>
        <UCard>
          <template #header>
            <h2 class="text-lg font-semibold">Crear análisis químico</h2>
            <p class="text-sm text-gray-600 dark:text-gray-400">
              Ingrese un nombre para identificar el análisis clínico.
            </p>
          </template>

          <div class="space-y-4">
            <label class="text-sm font-medium block mb-1">
              Nombre del análisis clínico
            </label>
            <UInput
              v-model="nombreAnalisis"
              placeholder="Ej. Paciente Juan Pérez"
              autofocus
            />
          </div>

          <template #footer>
            <div class="flex justify-end gap-3">
              <UButton
                color="neutral"
                variant="ghost"
                @click="mostrarModalAnalisis = false"
                :disabled="creandoAnalisis"
              >
                Cancelar
              </UButton>

              <UButton
                color="primary"
                :loading="creandoAnalisis"
                :disabled="!nombreAnalisis.trim()"
                @click="crearAnalisis"
              >
                Crear análisis
              </UButton>
            </div>
          </template>
        </UCard>
      </template>
    </UModal>
  </UApp>
</template>
