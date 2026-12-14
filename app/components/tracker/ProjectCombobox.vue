<script setup lang="ts">
import { Check, ChevronDown, Plus, X } from "@lucide/vue";
import { ComboboxAnchor, ComboboxInput, ComboboxRoot, ComboboxTrigger } from "reka-ui";

const props = withDefaults(defineProps<{
    /** Borderless for table rows, bordered like `<Input>` for forms */
    variant?: "inline" | "field";
    id?: string;
}>(), {
    variant: "field",
    id: undefined,
});

const project = defineModel<string>({ required: true });

const { projects, colorOf, addProject } = useTimeTracker();

const root = ref<InstanceType<typeof ComboboxRoot>>();
const query = ref("");
const open = ref(false);

const trimmed = computed(() => query.value.trim());
// Until the user types something else, the input shows the selected project: list everything
const typing = computed(() => trimmed.value.toLowerCase() !== project.value.toLowerCase());
const matches = computed(() => {
    if (!typing.value) return projects.value;
    const q = searchKey(trimmed.value);
    return projects.value
        .filter(p => searchKey(p.name).includes(q))
        .sort((a, b) => Number(searchKey(b.name).startsWith(q)) - Number(searchKey(a.name).startsWith(q)));
});
const canCreate = computed(() => !!trimmed.value && !projects.value.some(p => p.name.toLowerCase() === trimmed.value.toLowerCase()));

// Drop the selection when its project is deleted
watch(projects, () => {
    if (project.value && !projects.value.some(p => p.name === project.value)) project.value = "";
}, { deep: true });

// Keep Enter on the best match as the list changes
watch(matches, () => nextTick(() => root.value?.highlightFirstItem?.()));

function clear() {
    project.value = "";
    query.value = "";
}

// The selected project's name behaves like a select's value, not text: no caret to move, nothing to select.
// Backspace or Delete unselects it in one go; typing a character replaces it with a search starting with that character.
const caretKeys = new Set(["ArrowLeft", "ArrowRight", "Home", "End"]);
function onKeydown(event: KeyboardEvent) {
    if (!project.value || event.isComposing) return;
    if (event.key === "Backspace" || event.key === "Delete") {
        event.preventDefault();
        clear();
    }
    else if (event.key.length === 1 && !event.metaKey && !event.ctrlKey && !event.altKey) {
        event.preventDefault();
        clear();
        query.value = event.key;
        open.value = true;
    }
    else if (caretKeys.has(event.key) || ((event.metaKey || event.ctrlKey) && event.key === "a")) {
        event.preventDefault();
    }
}

// Double/triple click would highlight the name; a single click still focuses and opens the list
function onMousedown(event: MouseEvent) {
    if (project.value && event.detail > 1) event.preventDefault();
}

async function select(value: unknown) {
    const name = String(value ?? "");
    if (!projects.value.some(p => p.name === name) && !(await addProject(name))) return;
    project.value = name;
}
</script>

<template>
    <ComboboxRoot
        ref="root"
        v-model:open="open"
        :model-value="project"
        ignore-filter
        open-on-click
        @update:model-value="select"
    >
        <!-- Inline: like the description field, the hover highlight starts left of the column so the chip lines up with the rows -->
        <ComboboxAnchor
            class="relative flex min-w-0 items-center"
            :class="variant === 'field'
                ? 'h-9 rounded-md border bg-transparent shadow-xs focus-within:border-ring focus-within:ring-3 focus-within:ring-ring/50 dark:bg-input/30'
                : '-ml-2'"
        >
            <span
                v-if="project"
                class="pointer-events-none absolute size-3 rounded-xs"
                :class="variant === 'field' ? 'left-3' : 'left-2'"
                :style="{ background: colorOf(project) }"
            />
            <ComboboxInput
                :id="props.id"
                v-model="query"
                autocomplete="off"
                :display-value="value => String(value ?? '')"
                placeholder="Projet…"
                aria-label="Projet"
                :readonly="!!project"
                class="h-8 w-full min-w-0 truncate bg-transparent text-base outline-none placeholder:text-muted-foreground/70 placeholder:text-base"
                :class="[
                    variant === 'inline' && 'rounded-md font-medium hover:bg-muted focus:bg-muted',
                    project && 'cursor-pointer caret-transparent select-none',
                    // Room for the color chip on the left and the clear button on the right only once a project is picked
                    project ? (variant === 'field' ? 'pr-13 pl-8' : 'pr-12 pl-7') : (variant === 'field' ? 'pr-8 pl-3' : 'pr-7 pl-2'),
                ]"
                @keydown="onKeydown"
                @mousedown="onMousedown"
            />
            <TrackerTooltip v-if="project" text="Retirer le projet">
                <button
                    type="button"
                    aria-label="Retirer le projet"
                    class="absolute flex size-5 items-center justify-center rounded-sm text-muted-foreground hover:bg-accent hover:text-foreground"
                    :class="variant === 'field' ? 'right-7' : 'right-6'"
                    @click="clear"
                >
                    <X class="size-4" />
                </button>
            </TrackerTooltip>
            <ComboboxTrigger
                aria-label="Afficher les projets"
                class="absolute flex items-center text-muted-foreground"
                :class="variant === 'field' ? 'right-3' : 'right-2'"
            >
                <ChevronDown class="size-4" />
            </ComboboxTrigger>
        </ComboboxAnchor>

        <ComboboxList align="start" class="w-(--reka-combobox-trigger-width) min-w-56 p-1">
            <ComboboxViewport>
                <ComboboxItem v-for="p in matches" :key="p.name" :value="p.name">
                    <span class="size-3 shrink-0 rounded-xs" :style="{ background: colorOf(p.name) }" />
                    <span class="truncate">{{ p.name }}</span>
                    <ComboboxItemIndicator>
                        <Check />
                    </ComboboxItemIndicator>
                </ComboboxItem>
                <ComboboxItem v-if="canCreate" :value="trimmed">
                    <Plus />
                    <span class="truncate">Créer « {{ trimmed }} »</span>
                </ComboboxItem>
                <div v-if="!matches.length && !canCreate" class="px-2 py-6 text-center text-base text-muted-foreground">
                    Tapez un nom pour créer un projet
                </div>
            </ComboboxViewport>
        </ComboboxList>
    </ComboboxRoot>
</template>
