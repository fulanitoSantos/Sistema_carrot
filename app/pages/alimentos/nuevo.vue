<script setup lang="ts">
import { api } from "~/utils/api";

const loading = ref(false);
const mensaje = ref("");

const alimento = ref({
    codigo: "",
    nombre: "",
    grupo: "",
    subgrupo: "",
    valores: {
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
});

const guardarAlimento = async () => {
    mensaje.value = "";

    if (!alimento.value.codigo.trim()) {
        mensaje.value = "El código del alimento es obligatorio";
        return;
    }

    loading.value = true;

    try {
        await api("/alimentos", {
            method: "POST",
            body: alimento.value,
        });

        mensaje.value = "Alimento registrado correctamente";

        // limpiar formulario
        alimento.value.codigo = "";
        alimento.value.nombre = "";
        alimento.value.grupo = "";
        alimento.value.subgrupo = "";
    } catch (error: any) {
        mensaje.value = error?.data?.detail || "Error al registrar el alimento";
    } finally {
        loading.value = false;
    }
};
</script>

<template>
    <div class="max-w-6xl mx-auto bg-white p-6 rounded shadow">
        <h2 class="text-2xl font-bold mb-6">Añadir alimento</h2>

        <!-- ========================= -->
        <!-- Datos generales -->
        <!-- ========================= -->
        <section class="mb-8">
            <h3 class="text-lg font-semibold mb-4 border-b pb-1">
                Datos generales
            </h3>

            <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
                <div>
                    <label class="block text-sm font-medium mb-1">
                        Código
                    </label>
                    <input
                        v-model="alimento.codigo"
                        class="input font-mono"
                        placeholder="Ej: A001"
                    />
                </div>

                <div>
                    <label class="block text-sm font-medium mb-1">
                        Nombre del alimento
                    </label>
                    <input v-model="alimento.nombre" class="input" />
                </div>

                <div>
                    <label class="block text-sm font-medium mb-1">
                        Grupo
                    </label>
                    <input v-model="alimento.grupo" class="input" />
                </div>

                <div>
                    <label class="block text-sm font-medium mb-1">
                        Subgrupo
                    </label>
                    <input v-model="alimento.subgrupo" class="input" />
                </div>
            </div>
        </section>

        <!-- ========================= -->
        <!-- Macronutrientes -->
        <!-- ========================= -->
        <section class="mb-8">
            <h3 class="text-lg font-semibold mb-4 border-b pb-1">
                Macronutrientes (por 100 g)
            </h3>

            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                <div>
                    <label class="label">Energía (kcal)</label>
                    <input
                        v-model.number="alimento.valores.energia_kcal"
                        type="number"
                        class="input"
                    />
                </div>

                <div>
                    <label class="label">Humedad (%)</label>
                    <input
                        v-model.number="alimento.valores.humedad_pct"
                        type="number"
                        class="input"
                    />
                </div>

                <div>
                    <label class="label">Proteínas (g)</label>
                    <input
                        v-model.number="alimento.valores.proteinas_g"
                        type="number"
                        class="input"
                    />
                </div>

                <div>
                    <label class="label">Grasas (g)</label>
                    <input
                        v-model.number="alimento.valores.grasas_g"
                        type="number"
                        class="input"
                    />
                </div>

                <div>
                    <label class="label">Carbohidratos (g)</label>
                    <input
                        v-model.number="alimento.valores.carbohidratos_g"
                        type="number"
                        class="input"
                    />
                </div>

                <div>
                    <label class="label">Fibra (mg)</label>
                    <input
                        v-model.number="alimento.valores.fibra_mg"
                        type="number"
                        class="input"
                    />
                </div>

                <div>
                    <label class="label">Ceniza (g)</label>
                    <input
                        v-model.number="alimento.valores.ceniza_g"
                        type="number"
                        class="input"
                    />
                </div>
            </div>
        </section>

        <!-- ========================= -->
        <!-- Minerales -->
        <!-- ========================= -->
        <section class="mb-8">
            <h3 class="text-lg font-semibold mb-4 border-b pb-1">
                Minerales (mg)
            </h3>

            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                <div>
                    <label class="label">Calcio</label
                    ><input
                        v-model.number="alimento.valores.calcio_mg"
                        type="number"
                        class="input"
                    />
                </div>
                <div>
                    <label class="label">Fósforo</label
                    ><input
                        v-model.number="alimento.valores.fosforo_mg"
                        type="number"
                        class="input"
                    />
                </div>
                <div>
                    <label class="label">Hierro</label
                    ><input
                        v-model.number="alimento.valores.hierro_mg"
                        type="number"
                        class="input"
                    />
                </div>
                <div>
                    <label class="label">Sodio</label
                    ><input
                        v-model.number="alimento.valores.sodio_mg"
                        type="number"
                        class="input"
                    />
                </div>
                <div>
                    <label class="label">Potasio</label
                    ><input
                        v-model.number="alimento.valores.potasio_mg"
                        type="number"
                        class="input"
                    />
                </div>
                <div>
                    <label class="label">Zinc</label
                    ><input
                        v-model.number="alimento.valores.zinc_mg"
                        type="number"
                        class="input"
                    />
                </div>
            </div>
        </section>

        <!-- ========================= -->
        <!-- Vitaminas -->
        <!-- ========================= -->
        <section class="mb-8">
            <h3 class="text-lg font-semibold mb-4 border-b pb-1">Vitaminas</h3>

            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                <div>
                    <label class="label">Vitamina A (mcg)</label
                    ><input
                        v-model.number="alimento.valores.vitamina_a_mcg"
                        type="number"
                        class="input"
                    />
                </div>
                <div>
                    <label class="label">Vitamina B1 (mg)</label
                    ><input
                        v-model.number="alimento.valores.vitamina_b1_mg"
                        type="number"
                        class="input"
                    />
                </div>
                <div>
                    <label class="label">Vitamina B2 (mg)</label
                    ><input
                        v-model.number="alimento.valores.vitamina_b2_mg"
                        type="number"
                        class="input"
                    />
                </div>
                <div>
                    <label class="label">Niacina (mg)</label
                    ><input
                        v-model.number="alimento.valores.niacina_mg"
                        type="number"
                        class="input"
                    />
                </div>
                <div>
                    <label class="label">Vitamina C (mg)</label
                    ><input
                        v-model.number="alimento.valores.vitamina_c_mg"
                        type="number"
                        class="input"
                    />
                </div>
            </div>
        </section>

        <!-- Acción -->
        <button
            @click="guardarAlimento"
            :disabled="loading"
            class="bg-primary text-white px-8 py-2 rounded hover:bg-blue-800 disabled:opacity-50"
        >
            Guardar alimento
        </button>

        <p v-if="mensaje" class="mt-4 text-sm">
            {{ mensaje }}
        </p>
    </div>
</template>
