<script setup lang="ts">
import { createError, useAsyncData, useRoute } from "#imports";
import AnalisisQuimico from "~/components/AnalisisQuimico.vue";
import { api } from "~/utils/api";

const route = useRoute();
const analisisId = Number(route.params.id);

if (isNaN(analisisId)) {
  throw createError({
    statusCode: 400,
    statusMessage: "ID de análisis inválido",
  });
}

// Validar que exista
const { error } = await useAsyncData(`analisis-${analisisId}`, () =>
  api(`/analisis/${analisisId}`),
);

if (error.value) {
  throw createError({
    statusCode: 404,
    statusMessage: "Análisis no encontrado",
  });
}
</script>

<template>
  <AnalisisQuimico :analisis-id="analisisId" />
</template>
