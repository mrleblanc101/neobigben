<script setup lang="ts">
import type { TooltipContentProps } from "reka-ui";

// A tooltip on the element in the slot; without text, the element alone
defineProps<{ text?: string | null; side?: TooltipContentProps["side"] }>();
</script>

<template>
    <Tooltip v-if="text">
        <TooltipTrigger as-child>
            <slot />
        </TooltipTrigger>
        <TooltipContent :side="side" class="text-sm">
            {{ text }}
        </TooltipContent>
    </Tooltip>
    <slot v-else />
</template>
