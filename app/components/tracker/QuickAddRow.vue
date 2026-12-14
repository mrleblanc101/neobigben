<script setup lang="ts">
import { useEventListener } from "@vueuse/core";

const { addEntry, nextStart } = useTimeTracker();

const project = ref("");
const note = ref("");
const range = useTimeRange();
const noteInput = ref<HTMLTextAreaElement>();

// The start follows where the day's last entry ends, as long as the user hasn't typed a start of their own
watch(nextStart, (value, previous) => {
    if (!range.start.value || range.start.value === previous) range.setStart(value);
}, { immediate: true });

const saving = ref(false);
const canAdd = computed(() => !!project.value && range.valid.value);

async function add() {
    if (saving.value || !canAdd.value) return;
    saving.value = true;
    const added = await addEntry({
        project: project.value,
        start: formatMinutes(range.startMinutes.value!),
        end: formatMinutes(parseClock(range.end.value)!),
        note: note.value.trim(),
    });
    saving.value = false;
    if (added) {
        project.value = "";
        note.value = "";
        range.reset(nextStart.value);
    }
}

// "/" jumps to the quick-add description from anywhere on the page
useEventListener(window, "keydown", (event: KeyboardEvent) => {
    const tag = (document.activeElement as HTMLElement | null)?.tagName ?? "";
    if (event.key === "/" && !/INPUT|SELECT|TEXTAREA/.test(tag)) {
        event.preventDefault();
        noteInput.value?.focus();
    }
});

const fieldClass = "rounded-sm bg-transparent outline-none hover:bg-muted focus:bg-muted";
</script>

<template>
    <form :class="ENTRY_GRID" class="min-h-13 bg-muted/25 py-2" @submit.prevent="add" @keydown.capture="focusPreviousOnBackspace">
        <div class="-ml-1 flex items-center justify-center gap-0.5">
            <TrackerTooltip text="Début">
                <input
                    v-time-mask.advance
                    autocomplete="off"
                    :value="range.start.value"
                    inputmode="numeric"
                    maxlength="5"
                    placeholder="HH:MM"
                    aria-label="Début"
                    class="h-7 w-[calc(5ch+0.5rem+2px)] shrink-0 px-1 text-center font-mono text-base placeholder:text-muted-foreground"
                    :class="fieldClass"
                    @input="range.setStart(($event.target as HTMLInputElement).value)"
                >
            </TrackerTooltip>
            <span class="text-base text-muted-foreground">–</span>
            <TrackerDurationPresets
                class="relative flex shrink-0"
                :start="range.startMinutes.value"
                :minutes="range.durationMinutes.value ?? undefined"
                @duration="range.setDuration(formatMinutes($event))"
                @end="range.setEnd"
            >
                <TrackerTooltip text="Fin">
                    <input
                        v-time-mask.advance
                        autocomplete="off"
                        :value="range.end.value"
                        inputmode="numeric"
                        maxlength="5"
                        placeholder="HH:MM"
                        aria-label="Fin"
                        class="h-7 w-[calc(5ch+0.5rem+2px)] px-1 text-center font-mono text-base placeholder:text-muted-foreground"
                        :class="fieldClass"
                        @input="range.setEnd(($event.target as HTMLInputElement).value)"
                    >
                </TrackerTooltip>
                <TrackerTooltip v-if="range.endsNextDay.value" text="Se termine le lendemain : l’entrée sera séparée en deux à minuit">
                    <Badge
                        variant="outline"
                        class="absolute -top-2.5 -right-1.5 h-5 bg-background px-1.5 py-0 font-mono text-sm leading-none text-muted-foreground shadow-xs"
                    >
                        +1j
                    </Badge>
                </TrackerTooltip>
            </TrackerDurationPresets>
        </div>
        <TrackerTooltip text="Durée">
            <input
                v-time-mask
                autocomplete="off"
                :value="range.duration.value"
                inputmode="numeric"
                maxlength="5"
                placeholder="00:00"
                aria-label="Durée"
                :tabindex="range.endMinutes.value === null ? 0 : -1"
                class="mx-auto h-7 w-[calc(5ch+0.5rem+2px)] px-1 text-center font-mono text-base font-medium placeholder:text-muted-foreground"
                :class="fieldClass"
                @input="range.setDuration(($event.target as HTMLInputElement).value)"
            >
        </TrackerTooltip>
        <TrackerProjectCombobox v-model="project" variant="inline" />
        <!-- One line that grows with its content (CSS field-sizing); Enter adds the entry, Shift+Enter starts a new line -->
        <textarea
            ref="noteInput"
            v-model="note"
            autocomplete="off"
            rows="1"
            aria-label="Description"
            placeholder="Courte description..."
            class="-ml-2 field-sizing-content max-h-40 min-h-8 min-w-0 resize-none px-2 py-1.5 text-base wrap-anywhere placeholder:text-muted-foreground"
            :class="fieldClass"
            @keydown.enter.exact.prevent="add"
        />
        <div class="flex justify-end">
            <Button type="submit" size="sm" class="text-base" :disabled="saving || !canAdd">
                Ajouter
                <kbd class="flex h-5 items-baseline leading-none font-mono text-base">↵</kbd>
            </Button>
        </div>
    </form>
</template>
