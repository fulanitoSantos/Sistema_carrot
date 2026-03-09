<script setup lang="ts">
import { onMounted, ref, watch } from "vue";
import { api } from "~/utils/api";

// ============================
// PROPS
// ============================

const props = defineProps<{
  analisisId: number;
}>();

/* =====================================================
   PARÁMETROS GENERALES (NO MODIFICAR)
===================================================== */

const requerimientoEnergeticoTotal = ref(1200);
let saveTimeout: ReturnType<typeof setTimeout> | null = null;

const macronutrientes = ref([
  { nombre: "Proteína", porcentaje: 15, kcalPorGramo: 4 },
  { nombre: "Lípido", porcentaje: 30, kcalPorGramo: 9 },
  { nombre: "H. de carbono", porcentaje: 55, kcalPorGramo: 4 },
]);

const totalPorcentaje = computed(() =>
  macronutrientes.value.reduce((s, m) => s + m.porcentaje, 0),
);

const totalKcal = computed(
  () => (requerimientoEnergeticoTotal.value * totalPorcentaje.value) / 100,
);

const totalPorcentajeClase = computed(() =>
  totalPorcentaje.value === 100 ? "text-green-600" : "text-red-600",
);

const totalKcalClase = computed(() =>
  totalKcal.value === requerimientoEnergeticoTotal.value
    ? "text-green-600"
    : "text-red-600",
);

const macronutrientesCalculados = computed(() =>
  macronutrientes.value.map((m) => {
    const kcal = (requerimientoEnergeticoTotal.value * m.porcentaje) / 100;
    const gramos = kcal / m.kcalPorGramo;
    return { ...m, kcal, gramos };
  }),
);

const totalGramos = computed(() =>
  macronutrientesCalculados.value.reduce((s, m) => s + m.gramos, 0),
);
// ============================
// CARGA INICIAL
// ============================

onMounted(async () => {
  try {
    const res = await api(`/analisis/${props.analisisId}/parametros`);
    if (res?.requerimiento_energeticoTotal) {
      requerimientoEnergeticoTotal.value = res.requerimiento_energeticoTotal;
    }
  } catch {
    // análisis nuevo → usar valores por defecto
  }
});
/* =====================================================
   ETAPAS Y ALIMENTOS
===================================================== */

interface Alimento {
  codigo: string;
  nombre: string;
  grupo: string;
  subgrupo: string;
  gramos: number;
  base: any;
}

interface Etapa {
  nombre: string;
  alimentos: Alimento[];
  codigoInput: string;
  nombreInput: string;
  alimentoSeleccionado: any | null;
  sugerencias: any[];
  mostrarSugerencias: boolean;
}

const etapas = ref<Etapa[]>([]);
const nombreNuevaEtapa = ref("");

const iniciarEtapa = () => {
  if (!nombreNuevaEtapa.value.trim()) return;

  etapas.value.push({
    nombre: nombreNuevaEtapa.value.toUpperCase(),
    alimentos: [],
    codigoInput: "",
    nombreInput: "",
    alimentoSeleccionado: null,
    sugerencias: [],
    mostrarSugerencias: false,
  });

  nombreNuevaEtapa.value = "";
};

/* =====================================================
   BÚSQUEDA
===================================================== */

const buscarPorCodigo = async (etapa: Etapa) => {
  if (!etapa.codigoInput) return;

  const res = await api(
    `/alimentos/buscar?q=${encodeURIComponent(etapa.codigoInput)}`,
  );
  etapa.alimentoSeleccionado = res;
  etapa.nombreInput = res.nombre;
};

const buscarSugerencias = async (etapa: Etapa) => {
  if (etapa.nombreInput.length < 2) {
    etapa.sugerencias = [];
    etapa.mostrarSugerencias = false;
    return;
  }

  etapa.sugerencias = await api(
    `/alimentos/autocomplete?q=${encodeURIComponent(etapa.nombreInput)}`,
  );
  etapa.mostrarSugerencias = true;
};

const seleccionarSugerencia = async (etapa: Etapa, item: any) => {
  const res = await api(
    `/alimentos/buscar?q=${encodeURIComponent(item.codigo)}`,
  );
  etapa.codigoInput = res.codigo;
  etapa.nombreInput = res.nombre;
  etapa.alimentoSeleccionado = res;
  etapa.mostrarSugerencias = false;
};

const agregarAlimento = (etapa: Etapa) => {
  if (!etapa.alimentoSeleccionado) return;

  etapa.alimentos.push({
    codigo: etapa.alimentoSeleccionado.codigo,
    nombre: etapa.alimentoSeleccionado.nombre,
    grupo: etapa.alimentoSeleccionado.grupo,
    subgrupo: etapa.alimentoSeleccionado.subgrupo,
    gramos: 100,
    base: etapa.alimentoSeleccionado.valores,
  });

  etapa.codigoInput = "";
  etapa.nombreInput = "";
  etapa.alimentoSeleccionado = null;
};

const eliminarAlimento = (etapa: Etapa, idx: number) => {
  etapa.alimentos.splice(idx, 1);
};

const calcular = (a: Alimento, campo: string) => {
  return (a.base[campo] || 0) * (a.gramos / 100);
};
const subtotalEtapa = (etapa: Etapa) => {
  return etapa.alimentos.reduce(
    (acc, a) => {
      acc.gramos += a.gramos;
      acc.energia_kcal += calcular(a, "energia_kcal");
      acc.humedad_pct += calcular(a, "humedad_pct");
      acc.proteinas_g += calcular(a, "proteinas_g");
      acc.grasas_g += calcular(a, "grasas_g");
      acc.carbohidratos_g += calcular(a, "carbohidratos_g");
      acc.fibra_mg += calcular(a, "fibra_mg");
      acc.ceniza_g += calcular(a, "ceniza_g");

      acc.calcio_mg += calcular(a, "calcio_mg");
      acc.fosforo_mg += calcular(a, "fosforo_mg");
      acc.hierro_mg += calcular(a, "hierro_mg");
      acc.sodio_mg += calcular(a, "sodio_mg");
      acc.potasio_mg += calcular(a, "potasio_mg");
      acc.zinc_mg += calcular(a, "zinc_mg");

      acc.vitamina_a_mcg += calcular(a, "vitamina_a_mcg");
      acc.vitamina_b1_mg += calcular(a, "vitamina_b1_mg");
      acc.vitamina_b2_mg += calcular(a, "vitamina_b2_mg");
      acc.niacina_mg += calcular(a, "niacina_mg");
      acc.vitamina_c_mg += calcular(a, "vitamina_c_mg");

      return acc;
    },
    {
      gramos: 0,
      energia_kcal: 0,
      humedad_pct: 0,
      proteinas_g: 0,
      grasas_g: 0,
      carbohidratos_g: 0,
      fibra_mg: 0,
      ceniza_g: 0,

      calcio_mg: 0,
      fosforo_mg: 0,
      hierro_mg: 0,
      sodio_mg: 0,
      potasio_mg: 0,
      zinc_mg: 0,

      vitamina_a_mcg: 0,
      vitamina_b1_mg: 0,
      vitamina_b2_mg: 0,
      niacina_mg: 0,
      vitamina_c_mg: 0,
    },
  );
};
const totalDia = computed(() => {
  return etapas.value.reduce(
    (acc, etapa) => {
      const s = subtotalEtapa(etapa);

      acc.gramos += s.gramos;
      acc.energia_kcal += s.energia_kcal;
      acc.humedad_pct += s.humedad_pct;
      acc.proteinas_g += s.proteinas_g;
      acc.grasas_g += s.grasas_g;
      acc.carbohidratos_g += s.carbohidratos_g;
      acc.fibra_mg += s.fibra_mg;
      acc.ceniza_g += s.ceniza_g;

      acc.calcio_mg += s.calcio_mg;
      acc.fosforo_mg += s.fosforo_mg;
      acc.hierro_mg += s.hierro_mg;
      acc.sodio_mg += s.sodio_mg;
      acc.potasio_mg += s.potasio_mg;
      acc.zinc_mg += s.zinc_mg;

      acc.vitamina_a_mcg += s.vitamina_a_mcg;
      acc.vitamina_b1_mg += s.vitamina_b1_mg;
      acc.vitamina_b2_mg += s.vitamina_b2_mg;
      acc.niacina_mg += s.niacina_mg;
      acc.vitamina_c_mg += s.vitamina_c_mg;

      return acc;
    },
    {
      gramos: 0,
      energia_kcal: 0,
      humedad_pct: 0,
      proteinas_g: 0,
      grasas_g: 0,
      carbohidratos_g: 0,
      fibra_mg: 0,
      ceniza_g: 0,

      calcio_mg: 0,
      fosforo_mg: 0,
      hierro_mg: 0,
      sodio_mg: 0,
      potasio_mg: 0,
      zinc_mg: 0,

      vitamina_a_mcg: 0,
      vitamina_b1_mg: 0,
      vitamina_b2_mg: 0,
      niacina_mg: 0,
      vitamina_c_mg: 0,
    },
  );
});
const requerimientos = ref({
  gramos: 0,
  energia_kcal: 0,
  proteinas_g: 0,
  grasas_g: 0,
  carbohidratos_g: 0,
  fibra_mg: 0,
  calcio_mg: 0,
  fosforo_mg: 0,
  hierro_mg: 0,
  sodio_mg: 0,
  potasio_mg: 0,
  zinc_mg: 0,
  vitamina_a_mcg: 0,
  vitamina_b1_mg: 0,
  vitamina_b2_mg: 0,
  niacina_mg: 0,
  vitamina_c_mg: 0,
});

const camposResumen = computed(() => Object.keys(requerimientos.value));

const adecuacion = computed(() => {
  const r = requerimientos.value;
  const t = totalDia.value;

  const calc = (total: number, req: number) =>
    req > 0 ? (total / req) * 100 : 0;

  return {
    gramos: calc(t.gramos, r.gramos),
    energia_kcal: calc(t.energia_kcal, r.energia_kcal),
    proteinas_g: calc(t.proteinas_g, r.proteinas_g),
    grasas_g: calc(t.grasas_g, r.grasas_g),
    carbohidratos_g: calc(t.carbohidratos_g, r.carbohidratos_g),
    fibra_mg: calc(t.fibra_mg, r.fibra_mg),
    calcio_mg: calc(t.calcio_mg, r.calcio_mg),
    fosforo_mg: calc(t.fosforo_mg, r.fosforo_mg),
    hierro_mg: calc(t.hierro_mg, r.hierro_mg),
    sodio_mg: calc(t.sodio_mg, r.sodio_mg),
    potasio_mg: calc(t.potasio_mg, r.potasio_mg),
    zinc_mg: calc(t.zinc_mg, r.zinc_mg),
    vitamina_a_mcg: calc(t.vitamina_a_mcg, r.vitamina_a_mcg),
    vitamina_b1_mg: calc(t.vitamina_b1_mg, r.vitamina_b1_mg),
    vitamina_b2_mg: calc(t.vitamina_b2_mg, r.vitamina_b2_mg),
    vitamina_c_mg: calc(t.vitamina_c_mg, r.vitamina_c_mg),
  };
});

const gradoAdecuacion = computed(() => {
  if (requerimientoEnergeticoTotal.value <= 0) return 0;
  return (
    (totalDia.value.energia_kcal / requerimientoEnergeticoTotal.value) * 100
  );
});
const claseAdecuacion = computed(() => {
  if (gradoAdecuacion.value >= 90 && gradoAdecuacion.value <= 110)
    return "text-green-600";
  return "text-red-600";
});
const claseAdecuacionCampo = (valor?: number, req?: number) => {
  if (!req || typeof valor !== "number") {
    return "text-gray-700 dark:text-gray-300";
  }

  if (valor >= 95 && valor <= 105) {
    return "text-green-700 dark:text-green-400 bg-green-100 dark:bg-green-900/30 font-bold";
  }

  if (valor < 95) {
    return "text-orange-600 dark:text-orange-400 bg-orange-100 dark:bg-orange-900/30 font-bold";
  }

  return "text-red-700 dark:text-red-400 bg-red-100 dark:bg-red-900/30 font-bold";
};

const formatPercent = (value: number | undefined) => {
  if (typeof value !== "number" || isNaN(value)) return "0";
  return value.toFixed(0);
};
const moverEtapa = (from: number, to: number) => {
  if (to < 0 || to >= etapas.value.length) return;

  const etapasCopy = [...etapas.value];
  const [movida] = etapasCopy.splice(from, 1);
  etapasCopy.splice(to, 0, movida);

  etapas.value = etapasCopy;
};
watch(requerimientoEnergeticoTotal, (nuevoValor) => {
  if (nuevoValor <= 0) return;

  if (saveTimeout) clearTimeout(saveTimeout);

  saveTimeout = setTimeout(async () => {
    await api(`/analisis/${props.analisisId}/parametros`, {
      method: "POST",
      body: {
        requerimiento_energetico: nuevoValor,
      },
    });
  }, 800);
});
</script>

<template>
  <div class="max-w-full mx-auto">
    <h1 class="text-3xl font-bold mb-8 text-center">ANÁLISIS QUÍMICO</h1>
    <!-- ========================= -->
    <!-- PARÁMETROS GENERALES -->
    <!-- ========================= -->
    <section class="mb-10">
      <h2 class="text-xl font-semibold mb-4 border-b pb-1">
        Parámetros generales del cálculo
      </h2>

      <div class="flex items-center gap-4 mb-4">
        <span class="font-medium">Requerimiento energético total</span>
        <input
          type="number"
          v-model.number="requerimientoEnergeticoTotal"
          class="input w-32 text-center"
        />
        <span class="font-semibold">kcal</span>
      </div>

      <table
        class="w-full text-sm table-fixed border border-gray-300 dark:border-gray-700 rounded-lg overflow-hidden"
      >
        <thead
          class="bg-gray-200 dark:bg-gray-700 text-gray-900 dark:text-gray-100"
        >
          <tr>
            <th
              class="border border-gray-300 dark:border-gray-600 px-3 py-2 font-semibold text-center"
            >
              Macronutriente
            </th>
            <th
              class="border border-gray-300 dark:border-gray-600 px-3 py-2 font-semibold text-center"
            >
              %
            </th>
            <th
              class="border border-gray-300 dark:border-gray-600 px-3 py-2 font-semibold text-center"
            >
              Kcal
            </th>
            <th
              class="border border-gray-300 dark:border-gray-600 px-3 py-2 font-semibold text-center"
            >
              Gramos
            </th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="m in macronutrientes" :key="m.nombre">
            <td
              class="border-gray-300 dark:border-gray-700 px-3 py-2 text-gray-800 dark:text-gray-200"
            >
              {{ m.nombre }}
            </td>
            <td class="border p-2 text-center">
              <input
                type="number"
                v-model.number="m.porcentaje"
                class="input w-20 text-center"
              />
            </td>
            <td class="border p-2 text-right font-mono">
              {{
                ((requerimientoEnergeticoTotal * m.porcentaje) / 100).toFixed(2)
              }}
            </td>
            <td class="border p-2 text-right font-mono">
              {{
                (
                  (requerimientoEnergeticoTotal * m.porcentaje) /
                  100 /
                  m.kcalPorGramo
                ).toFixed(2)
              }}
            </td>
          </tr>
          <tr class="font-semibold bg-gray-100 dark:bg-gray-800">
            <td class="border p-2">TOTAL</td>
            <td class="border p-2 text-center" :class="totalPorcentajeClase">
              {{ totalPorcentaje.toFixed(2) }}
            </td>
            <td class="border p-2 text-right font-mono" :class="totalKcalClase">
              {{ totalKcal.toFixed(2) }}
            </td>
            <td class="border p-2 text-right font-mono">
              {{ totalGramos.toFixed(2) }}
            </td>
          </tr>
        </tbody>
      </table>
    </section>
    <section class="mb-10">
      <h2 class="text-xl font-semibold mb-4 border-b pb-1">
        Orden de las etapas
      </h2>

      <div class="space-y-2">
        <div
          v-for="(etapa, index) in etapas"
          :key="etapa.nombre"
          class="flex items-center justify-between border border-gray-300 dark:border-gray-700 rounded-md bg-white dark:bg-gray-800 px-3 py-2"
        >
          <span class="font-semibold">
            {{ index + 1 }}. {{ etapa.nombre }}
          </span>

          <div class="flex gap-2">
            <button
              class="px-2 py-1 bg-gray-300 dark:bg-gray-700 text-gray-900 dark:text-gray-100 rounded"
              :disabled="index === 0"
              @click="moverEtapa(index, index - 1)"
            >
              ↑
            </button>

            <button
              class="px-2 py-1 bg-gray-300 dark:bg-gray-700 text-gray-900 dark:text-gray-100 rounded"
              :disabled="index === etapas.length - 1"
              @click="moverEtapa(index, index + 1)"
            >
              ↓
            </button>
          </div>
        </div>
      </div>
    </section>

    <section>
      <div class="flex gap-4 mb-6">
        <input
          v-model="nombreNuevaEtapa"
          placeholder="Nombre de la etapa"
          class="input w-80"
        />
        <button
          @click="iniciarEtapa"
          class="bg-primary text-white px-4 py-2 rounded"
        >
          Iniciar etapa
        </button>
      </div>

      <div
        v-for="etapa in etapas"
        :key="etapa.nombre"
        class="mb-10 border p-4 rounded"
      >
        <h3 class="font-bold mb-4 text-lg">{{ etapa.nombre }}</h3>

        <!-- BUSCADOR -->
        <div class="grid grid-cols-3 gap-4 mb-4">
          <input
            v-model="etapa.codigoInput"
            @blur="buscarPorCodigo(etapa)"
            placeholder="Código"
            class="input text-right"
          />

          <div class="relative">
            <input
              v-model="etapa.nombreInput"
              @input="buscarSugerencias(etapa)"
              placeholder="Nombre del alimento"
              class="input w-full"
            />
            <ul
              v-if="etapa.mostrarSugerencias"
              class="absolute z-20 w-full max-h-40 overflow-auto bg-white dark:bg-gray-800 border border-gray-300 dark:border-gray-600 rounded-md shadow-lg"
            >
              <li
                v-for="item in etapa.sugerencias"
                :key="item.codigo"
                @click="seleccionarSugerencia(etapa, item)"
                class="px-3 py-2 cursor-pointer text-gray-900 dark:text-gray-100 hover:bg-gray-300 dark:hover:bg-gray-700"
              >
                {{ item.nombre }}
              </li>
            </ul>
          </div>

          <button
            @click="agregarAlimento(etapa)"
            class="bg-green-600 text-white rounded"
          >
            Añadir alimento
          </button>
        </div>

        <!-- TABLA -->
        <div class="overflow-x-auto">
          <table
            class="w-full text-xs table-fixed border border-gray-300 dark:border-gray-700 rounded-lg overflow-hidden"
          >
            <thead
              class="bg-gray-300 dark:bg-gray-700 text-gray-900 dark:text-gray-100"
            >
              <tr>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Código
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Nombre
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Grupo
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Subgrupo
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center w-20"
                >
                  g
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Kcal
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Hum %
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Prot
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Grasa
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  CH
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Fibra
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Ceniza
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Ca
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  P
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Fe
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Na
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  K
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Zn
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Vit A
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  B1
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  B2
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Niac
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center"
                >
                  Vit C
                </th>
                <th
                  class="border border-gray-300 dark:border-gray-600 px-2 py-1 font-semibold text-center w-10"
                ></th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="(a, idx) in etapa.alimentos"
                :key="idx"
                class="odd:bg-white even:bg-gray-50 dark:odd:bg-gray-800 dark:even:bg-gray-900"
              >
                <td
                  class="border border-gray-300 dark:border-gray-700 px-2 py-1 text-center font-mono text-gray-800 dark:text-gray-200"
                >
                  {{ a.codigo }}
                </td>
                <td
                  class="border border-gray-300 dark:border-gray-700 px-2 py-1 text-left font-mono text-gray-800 dark:text-gray-200"
                >
                  {{ a.nombre }}
                </td>
                <td
                  class="border border-gray-300 dark:border-gray-700 px-2 py-1 text-left font-mono text-gray-800 dark:text-gray-200"
                >
                  {{ a.grupo }}
                </td>
                <td
                  class="border border-gray-300 dark:border-gray-700 px-2 py-1 text-left font-mono text-gray-800 dark:text-gray-200"
                >
                  {{ a.subgrupo }}
                </td>
                <td>
                  <input
                    type="number"
                    v-model.number="a.gramos"
                    class="input w-20 text-right"
                  />
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "energia_kcal").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "humedad_pct").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "proteinas_g").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "grasas_g").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "carbohidratos_g").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "fibra_mg").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "ceniza_g").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "calcio_mg").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "fosforo_mg").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "hierro_mg").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "sodio_mg").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "potasio_mg").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "zinc_mg").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "vitamina_a_mcg").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "vitamina_b1_mg").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "vitamina_b2_mg").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "niacina_mg").toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ calcular(a, "vitamina_c_mg").toFixed(2) }}
                </td>
                <td class="text-center">
                  <button
                    @click="eliminarAlimento(etapa, idx)"
                    class="text-red-600"
                  >
                    ✕
                  </button>
                </td>
              </tr>
              <tr
                class="font-semibold bg-gray-200 dark:bg-gray-800 border-t-2 border-gray-400 dark:border-gray-600"
              >
                <td colspan="4" class="text-right pr-2">
                  TOTAL {{ etapa.nombre }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).gramos.toFixed(2) }}
                </td>

                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).energia_kcal.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).humedad_pct.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).proteinas_g.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).grasas_g.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).carbohidratos_g.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).fibra_mg.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).ceniza_g.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).calcio_mg.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).fosforo_mg.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).hierro_mg.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).sodio_mg.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).potasio_mg.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).zinc_mg.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).vitamina_a_mcg.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).vitamina_b1_mg.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).vitamina_b2_mg.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).niacina_mg.toFixed(2) }}
                </td>
                <td class="text-right font-mono">
                  {{ subtotalEtapa(etapa).vitamina_c_mg.toFixed(2) }}
                </td>

                <td></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>
    <!-- ========================= -->
    <!-- RESUMEN DIARIO -->
    <!-- ========================= -->
    <section class="mt-12">
      <h2 class="text-xl font-semibold mb-4 border-b pb-1 text-center">
        Resumen diario
      </h2>

      <div class="overflow-x-auto">
        <table
          class="w-full text-xs table-fixed whitespace-nowrap min-w-[1800px] border border-gray-300 dark:border-gray-700 rounded-lg overflow-hidden"
        >
          <thead
            class="bg-gray-300 dark:bg-gray-700 text-gray-900 dark:text-gray-100"
          >
            <tr>
              <th class="text-center w-32">Concepto</th>

              <th class="text-center">g</th>

              <th class="text-center">
                <UTooltip text="Energía (kcal)">
                  <span class="cursor-help">Kcal</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Humedad (%)">
                  <span class="cursor-help">Hum %</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Proteínas (g)">
                  <span class="cursor-help">Prot</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Grasas (g)">
                  <span class="cursor-help">Grasa</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Carbohidratos (g)">
                  <span class="cursor-help">CH</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Fibra (mg)">
                  <span class="cursor-help">Fibra</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Ceniza (g)">
                  <span class="cursor-help">Ceniza</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Calcio (mg)">
                  <span class="cursor-help">Ca</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Fósforo (mg)">
                  <span class="cursor-help">P</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Hierro (mg)">
                  <span class="cursor-help">Fe</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Sodio (mg)">
                  <span class="cursor-help">Na</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Potasio (mg)">
                  <span class="cursor-help">K</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Zinc (mg)">
                  <span class="cursor-help">Zn</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Vitamina A (mcg)">
                  <span class="cursor-help">Vit A</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Vitamina B1 (mg)">
                  <span class="cursor-help">B1</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Vitamina B2 (mg)">
                  <span class="cursor-help">B2</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Niacina (mg)">
                  <span class="cursor-help">Niac</span>
                </UTooltip>
              </th>

              <th class="text-center">
                <UTooltip text="Vitamina C (mg)">
                  <span class="cursor-help">Vit C</span>
                </UTooltip>
              </th>
            </tr>
          </thead>

          <tbody>
            <!-- TOTAL GENERAL -->
            <tr class="bg-green-100 dark:bg-green-900/30 font-semibold">
              <td class="text-right pr-2">Total gral</td>

              <td class="text-right font-mono">
                {{ totalDia.gramos.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.energia_kcal.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.humedad_pct.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.proteinas_g.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.grasas_g.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.carbohidratos_g.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.fibra_mg.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.ceniza_g.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.calcio_mg.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.fosforo_mg.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.hierro_mg.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.sodio_mg.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.potasio_mg.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.zinc_mg.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.vitamina_a_mcg.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.vitamina_b1_mg.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.vitamina_b2_mg.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.niacina_mg.toFixed(2) }}
              </td>
              <td class="text-right font-mono">
                {{ totalDia.vitamina_c_mg.toFixed(2) }}
              </td>
            </tr>

            <!-- REQUERIMIENTO -->
            <tr class="bg-green-100 dark:bg-green-900/30 font-semibold">
              <td class="text-right pr-2 font-semibold">Req.</td>

              <td v-for="campo in camposResumen" :key="campo">
                <input
                  v-model.number="requerimientos[campo]"
                  class="input w-20 text-right"
                />
              </td>
            </tr>

            <!-- % ADECUACIÓN -->
            <tr class="bg-blue-50 dark:bg-green-900/30 font-semibold">
              <td class="text-right pr-2">% adec</td>

              <td
                v-for="campo in camposResumen"
                :key="campo"
                class="text-right font-mono px-2 py-1"
                :class="
                  claseAdecuacionCampo(adecuacion[campo], requerimientos[campo])
                "
              >
                {{ formatPercent(adecuacion[campo]) }}%
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <section class="mt-6">
      <div class="flex items-center gap-4">
        <span class="font-semibold"> Grado de adecuación energética: </span>
        <span class="font-bold text-lg" :class="claseAdecuacion">
          {{ gradoAdecuacion.toFixed(2) }} %
        </span>
      </div>

      <p class="text-sm text-gray-600 mt-1">
        Adecuado: 90–110 % del requerimiento energético total
      </p>
    </section>
  </div>
</template>
