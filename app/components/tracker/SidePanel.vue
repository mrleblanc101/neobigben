<script setup lang="ts">
import { Eye, EyeOff, Funnel, FunnelX } from "@lucide/vue";

const { date, isToday, weekDates, dayTotals, weekTotals, totalsOn, dayGoal, weekGoal, excludeCopied, selectedDayOnly } = useTimeTracker();

const tabs = ["Résumé", "Projets"] as const;
// Shared state, so the tab survives the off-canvas closing
const tab = useState<(typeof tabs)[number]>("tracker:panel-tab", () => "Résumé");

// One card per day of the week, or the selected day only
const dayCards = computed(() => {
    if (selectedDayOnly.value) {
        const d = date.value;
        return [
            {
                key: dateKey(d),
                title: isToday.value ? "Aujourd’hui" : DAY_NAMES[d.getDay()]!,
                subtitle: isToday.value ? `${DAY_NAMES[d.getDay()]} ${d.getDate()}` : `${d.getDate()} ${MONTH_NAMES[d.getMonth()]}`,
                totals: dayTotals.value,
                goal: dayGoal.value,
            },
        ];
    }
    return weekDates.value.map(d => {
        const weekend = d.getDay() === 0 || d.getDay() === 6;
        return {
            key: dateKey(d),
            title: DAY_NAMES[d.getDay()]!,
            subtitle: `${d.getDate()} ${MONTH_NAMES[d.getMonth()]}`,
            totals: totalsOn(d),
            goal: weekend ? 0 : dayGoal.value,
        };
    });
});
</script>

<template>
    <aside class="flex min-w-0 flex-col gap-4 p-5">
        <div class="grid grid-cols-2 gap-0.5 rounded-lg bg-muted p-1">
            <button
                v-for="label in tabs"
                :key="label"
                type="button"
                class="h-8 truncate rounded-md px-1 text-base font-medium"
                :class="tab === label ? 'bg-background text-foreground shadow-xs' : 'text-muted-foreground'"
                @click="tab = label"
            >
                {{ label }}
            </button>
        </div>

        <template v-if="tab === 'Résumé'">
            <div class="flex items-center justify-between gap-2">
                <div class="flex min-w-0 flex-col gap-0.5">
                    <span class="text-lg font-semibold tracking-tight">{{ weekTitle(date) }}</span>
                    <span class="text-sm text-muted-foreground">{{ weekRange(date) }}</span>
                </div>
                <TooltipProvider>
                    <div class="flex shrink-0 items-center gap-1">
                        <Tooltip>
                            <TooltipTrigger as-child>
                                <button
                                    type="button"
                                    aria-label="Exclure les entrées copiées dans NetSuite"
                                    :aria-pressed="excludeCopied"
                                    class="flex size-9 items-center justify-center rounded-md border text-muted-foreground hover:bg-accent aria-pressed:bg-accent aria-pressed:text-foreground"
                                    @click="excludeCopied = !excludeCopied"
                                >
                                    <component :is="excludeCopied ? EyeOff : Eye" class="size-4" />
                                </button>
                            </TooltipTrigger>
                            <TooltipContent class="text-sm">
                                {{ excludeCopied ? "Inclure les entrées copiées dans NetSuite" : "Exclure les entrées copiées dans NetSuite" }}
                            </TooltipContent>
                        </Tooltip>
                        <Tooltip>
                            <TooltipTrigger as-child>
                                <button
                                    type="button"
                                    aria-label="Afficher seulement le jour sélectionné"
                                    :aria-pressed="selectedDayOnly"
                                    class="flex size-9 items-center justify-center rounded-md border text-muted-foreground hover:bg-accent aria-pressed:bg-accent aria-pressed:text-foreground"
                                    @click="selectedDayOnly = !selectedDayOnly"
                                >
                                    <component :is="selectedDayOnly ? FunnelX : Funnel" class="size-4" />
                                </button>
                            </TooltipTrigger>
                            <TooltipContent class="text-sm">
                                {{ selectedDayOnly ? "Afficher tous les jours de la semaine" : "Afficher seulement le jour sélectionné" }}
                            </TooltipContent>
                        </Tooltip>
                    </div>
                </TooltipProvider>
            </div>
            <TrackerSummaryCard v-for="card in dayCards" :key="card.key" :title="card.title" :subtitle="card.subtitle" :totals="card.totals" :goal="card.goal" />
            <TrackerSummaryCard :title="weekTitle(date)" :subtitle="weekRange(date)" :totals="weekTotals" :goal="weekGoal" />
        </template>
        <TrackerProjectList v-else />
    </aside>
</template>
