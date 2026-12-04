<script setup lang="ts">
import { Power } from "lucide-vue-next";
import { type Component, computed } from "vue";

import type { ActuatorRuntimeState } from "../../types/api";

interface Props {
    title: string;
    description: string;
    icon: Component;
    state: ActuatorRuntimeState | null;
    busy?: boolean;
    disabled?: boolean;
    error?: string;
}

const props = withDefaults(defineProps<Props>(), {
    busy: false,
    disabled: false,
    error: "",
});

const emit = defineEmits<{
    toggle: [];
}>();

const powerLabel = computed(() => {
    if (!props.state) return "Power: Unknown";
    return props.state.on ? "Power: On" : "Power: Off";
});

const controlsDisabled = computed(() => props.disabled || props.busy || !props.state);
</script>

<template>
    <div class="rounded-2xl border border-gray-200 bg-white p-5 shadow-sm">
        <div
            class="flex h-11 w-11 items-center justify-center rounded-xl"
            :class="state?.on ? 'bg-emerald-50 text-emerald-600' : 'bg-gray-100 text-gray-500'"
        >
            <component :is="icon" :size="22" />
        </div>

        <div class="mt-5">
            <h3 class="font-semibold text-gray-900">
                {{ title }}
            </h3>

            <p class="mt-1 text-sm text-gray-500">
                {{ description }}
            </p>

            <p class="mt-2 text-xs text-gray-500">
                {{ powerLabel }}
            </p>
        </div>

        <button
            type="button"
            :disabled="controlsDisabled"
            @click="emit('toggle')"
            class="mt-4 flex w-full items-center justify-center gap-2 rounded-xl px-4 py-2.5 text-sm font-semibold transition disabled:cursor-not-allowed disabled:bg-gray-100 disabled:text-gray-400"
            :class="
                state?.on
                    ? 'bg-gray-100 text-gray-700 hover:bg-gray-200'
                    : 'bg-emerald-600 text-white hover:bg-emerald-700'
            "
        >
            <Power :size="16" />
            {{ state?.on ? "Turn Off" : "Turn On" }}
        </button>

        <p v-if="error" class="mt-3 text-xs text-rose-600">
            {{ error }}
        </p>
    </div>
</template>
