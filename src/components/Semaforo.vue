<!-- eslint-disable vue/multi-word-component-names -->
<script setup>
import { computed, onBeforeUnmount, ref } from 'vue'

const tiempoVerde = ref(3)
const DURACION_AMARILLO_MS = 1000
const DURACION_ROJO_MS = computed(() => Math.max(1000, Math.round(tiempoVerde.value * 1000)))
const luzActiva = ref('verde')
const enMarcha = ref(false)
const tiempoRestante = ref(tiempoVerde.value * 1000)

let idTemporizador = null
let idPulso = null
let inicioFase = 0

const luces = [
    { id: 'verde', texto: 'Verde' },
    { id: 'amarillo', texto: 'Amarillo' },
    { id: 'rojo', texto: 'Rojo' },
]

const etiquetaFase = computed(() => {
    if (luzActiva.value === 'verde') return 'Verde'
    if (luzActiva.value === 'amarillo') return 'Amarillo'
    return 'Rojo'
})

const textoRestante = computed(() => `${(tiempoRestante.value / 1000).toFixed(1)} s`)

function limpiarTemporizadores() {
    if (idTemporizador !== null) {
        window.clearTimeout(idTemporizador)
        idTemporizador = null
    }

    if (idPulso !== null) {
        window.clearInterval(idPulso)
        idPulso = null
    }
}

function duracionFase(fase) {
    if (fase === 'verde') return Math.max(1000, Math.round(tiempoVerde.value * 1000))
    if (fase === 'amarillo') return DURACION_AMARILLO_MS
    return DURACION_ROJO_MS.value
}

function sincronizarRestante() {
    const transcurrido = Date.now() - inicioFase
    tiempoRestante.value = Math.max(0, duracionFase(luzActiva.value) - transcurrido)
}

function iniciarFase(fase) {
    limpiarTemporizadores()

    luzActiva.value = fase
    inicioFase = Date.now()
    tiempoRestante.value = duracionFase(fase)

    idPulso = window.setInterval(sincronizarRestante, 50)
    idTemporizador = window.setTimeout(() => {
        if (!enMarcha.value) return

        if (fase === 'verde') {
            iniciarFase('amarillo')
            return
        }

        if (fase === 'amarillo') {
            iniciarFase('rojo')
            return
        }

        iniciarFase('verde')
    }, duracionFase(fase))
}

function aplicarTiempoVerde() {
    tiempoVerde.value = Math.max(1, Number(tiempoVerde.value) || 1)

    if (!enMarcha.value) {
        if (luzActiva.value === 'verde') {
            tiempoRestante.value = duracionFase('verde')
        } else if (luzActiva.value === 'rojo') {
            tiempoRestante.value = DURACION_ROJO_MS.value
        }
    }
}

function iniciarSemaforo() {
    enMarcha.value = true
    iniciarFase('verde')
}

onBeforeUnmount(limpiarTemporizadores)
</script>

<template>
    <main class="min-h-svh overflow-hidden bg-slate-950 px-3 py-3 text-slate-100 sm:px-4 sm:py-4 lg:px-6 lg:py-5">
        <section
            class="mx-auto flex h-[calc(100svh-1.5rem)] w-full max-w-6xl flex-col gap-3 sm:h-[calc(100svh-2rem)] lg:gap-4">
            <header
                class="grid gap-3 rounded-3xl border border-white/10 bg-white/5 p-4 shadow-[0_24px_70px_rgba(2,6,23,0.36)] backdrop-blur md:grid-cols-[1.1fr_0.9fr] md:items-center sm:p-5">
                <div class="space-y-2">
                    <p class="text-[0.7rem] font-semibold uppercase tracking-[0.3em] text-slate-400">
                        Curso básico de Vue
                    </p>
                    <h1 class="text-2xl font-black tracking-tight text-white sm:text-3xl lg:text-[2.35rem]">
                        Semáforo con tiempo configurable
                    </h1>
                </div>
            </header>

            <section class="grid flex-1 min-h-0 gap-3 lg:grid-cols-[0.78fr_1.22fr] lg:gap-4">
                <article
                    class="grid content-between gap-3 rounded-3xl border border-white/10 bg-slate-950/60 p-4 shadow-[0_24px_70px_rgba(2,6,23,0.36)] backdrop-blur sm:p-4 lg:max-w-[24rem]">
                    <div class="space-y-3">
                        <div>
                            <p class="text-[0.7rem] font-semibold uppercase tracking-[0.3em] text-slate-400">
                                Configuración</p>
                            <h2 class="mt-2 text-lg font-bold text-white sm:text-xl">Tiempo del verde</h2>
                        </div>

                        <div class="grid gap-2">
                            <label for="tiempo-verde" class="text-sm font-medium text-slate-200">Duración en
                                segundos</label>
                            <div
                                class="flex items-center gap-2 rounded-2xl border border-white/10 bg-white/5 px-3 py-2.5">
                                <input id="tiempo-verde" v-model.number="tiempoVerde" type="number" min="1" step="0.5"
                                    class="w-full bg-transparent text-base font-semibold text-white outline-none placeholder:text-slate-500" />
                                <span class="text-sm text-slate-400">s</span>
                            </div>
                            <p class="text-xs text-slate-400 sm:text-sm">El siguiente ciclo aplicará este valor al
                                verde.</p>
                        </div>
                    </div>

                    <div class="grid gap-2">
                        <button type="button"
                            class="rounded-2xl border border-white/10 bg-white/5 px-3 py-2.5 text-sm font-semibold text-white transition hover:bg-white/10 disabled:cursor-not-allowed disabled:opacity-40"
                            @click="aplicarTiempoVerde">
                            Aplicar
                        </button>
                        <button type="button"
                            class="rounded-2xl border border-white/10 bg-white/5 px-3 py-2.5 text-sm font-semibold text-white transition hover:bg-white/10 disabled:cursor-not-allowed disabled:opacity-40"
                            :disabled="enMarcha" @click="iniciarSemaforo">
                            Iniciar
                        </button>
                    </div>
                </article>

                <article
                    class="grid min-h-0 rounded-3xl border border-white/10 bg-slate-950/60 p-4 shadow-[0_24px_70px_rgba(2,6,23,0.36)] backdrop-blur sm:p-5">
                    <div class="flex min-h-0 flex-col justify-between gap-3">
                        <div class="flex items-center justify-between gap-3">
                            <div>
                                <p class="text-[0.7rem] font-semibold uppercase tracking-[0.3em] text-slate-400">Vista
                                    en vivo</p>
                                <h2 class="mt-2 text-lg font-bold text-white sm:text-xl">Semáforo</h2>
                            </div>

                            <div class="rounded-2xl border border-white/10 bg-white/5 px-3 py-2 text-right">
                                <span
                                    class="block text-[0.68rem] uppercase tracking-[0.22em] text-slate-400">Tiempo</span>
                                <strong class="mt-1 block text-sm font-semibold text-white sm:text-base">{{
                                    textoRestante }}</strong>
                            </div>
                        </div>

                        <div class="flex flex-1 min-h-0 items-center justify-end">
                            <div
                                class="flex h-full w-1/3 mx-auto max-w-[19rem] flex-col justify-center gap-2 sm:max-w-[22rem] lg:max-w-[24rem]">

                                <div
                                    class="flex flex-col gap-2 h-full place-items-center rounded-[1.75rem] border border-white/10 bg-linear-to-b from-slate-700 to-slate-950 p-3 sm:gap-3 sm:p-4">
                                    <div v-for="luz in luces" :key="luz.id"
                                        class="relative aspect-square w-2/3 rounded-full border border-white/10 bg-slate-900 shadow-[inset_0_0_18px_rgba(255,255,255,0.05)] transition duration-200"
                                        :class="{
                                            'bg-[radial-gradient(circle_at_35%_30%,#dcfce7,#4ade80_40%,#14532d_100%)] shadow-[0_0_26px_rgba(74,222,128,0.45),inset_0_0_14px_rgba(255,255,255,0.16)]': luzActiva === 'verde' && luz.id === 'verde',
                                            'bg-[radial-gradient(circle_at_35%_30%,#fef3c7,#fbbf24_38%,#92400e_100%)] shadow-[0_0_26px_rgba(251,191,36,0.45),inset_0_0_14px_rgba(255,255,255,0.16)]': luzActiva === 'amarillo' && luz.id === 'amarillo',
                                            'bg-[radial-gradient(circle_at_35%_30%,#fecdd3,#fb7185_36%,#991b1b_100%)] shadow-[0_0_26px_rgba(251,113,133,0.5),inset_0_0_14px_rgba(255,255,255,0.16)]': luzActiva === 'rojo' && luz.id === 'rojo',
                                        }">
                                        <span
                                            class="absolute inset-[18%] rounded-full bg-[radial-gradient(circle_at_30%_28%,rgba(255,255,255,0.22),transparent_55%)] opacity-60"></span>
                                        <span class="sr-only">{{ luz.texto }}</span>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div class="rounded-2xl border border-white/10 bg-white/5 px-3 py-2.5">
                            <span class="block text-[0.68rem] uppercase tracking-[0.22em] text-slate-400">Fase
                                actual</span>
                            <strong class="mt-1 block text-sm font-semibold text-white sm:text-base">{{ etiquetaFase
                                }}</strong>
                        </div>
                    </div>
                </article>
            </section>
        </section>
    </main>
</template>

<style scoped>
:global(body) {
    overflow: hidden;
    background:
        radial-gradient(circle at top, rgba(59, 130, 246, 0.18), transparent 36%),
        radial-gradient(circle at 80% 20%, rgba(16, 185, 129, 0.12), transparent 28%),
        linear-gradient(180deg, #07111f 0%, #040814 100%);
}
</style>