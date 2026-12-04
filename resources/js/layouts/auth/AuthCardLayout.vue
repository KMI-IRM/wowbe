<script setup lang="ts">
import AppLogoIcon from '@/components/AppLogoIcon.vue';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card';
import { langURL } from '@/lib/utils';
import { Link } from '@inertiajs/vue3';
import { FolderGit2 } from 'lucide-vue-next';

defineProps<{
    title?: string;
    description?: string;
}>();

const buildCommit = import.meta.env.VITE_BUILD_COMMIT;
const buildTag = import.meta.env.VITE_BUILD_TAG;
</script>

<template>
    <div class="bg-muted flex min-h-svh flex-col items-center justify-center gap-6 p-6 md:p-10">
        <div class="flex w-full max-w-md flex-col gap-6">
            <Link :href="route('dashboard')" class="flex items-center gap-2 self-center font-medium">
                <div class="flex h-9 w-9 items-center justify-center">
                    <AppLogoIcon class="size-9 fill-current text-black dark:text-white" />
                </div>
            </Link>

            <div class="text-center text-sm">
                <a
                    :href="langURL('fr')"
                    class="text-foreground underline decoration-neutral-300 underline-offset-4 transition-colors duration-300 ease-out hover:decoration-current! dark:decoration-neutral-500"
                >
                    Français
                </a>
                &bull;
                <a
                    :href="langURL('nl')"
                    class="text-foreground underline decoration-neutral-300 underline-offset-4 transition-colors duration-300 ease-out hover:decoration-current! dark:decoration-neutral-500"
                >
                    Nederlands
                </a>
                &bull;
                <a
                    :href="langURL('en')"
                    class="text-foreground underline decoration-neutral-300 underline-offset-4 transition-colors duration-300 ease-out hover:decoration-current! dark:decoration-neutral-500"
                >
                    English
                </a>
            </div>

            <div class="flex flex-col gap-6">
                <Card class="rounded-xl">
                    <CardHeader class="px-10 pt-8 pb-0 text-center">
                        <CardTitle class="text-xl">{{ title }}</CardTitle>
                        <CardDescription>
                            {{ description }}
                        </CardDescription>
                    </CardHeader>
                    <CardContent class="px-10 py-8">
                        <slot />
                    </CardContent>
                </Card>
            </div>

            <div class="flex justify-center gap-4 text-xs text-neutral-400 group-data-[collapsible=icon]:hidden dark:text-neutral-600">
                <div v-if="buildTag">{{ buildTag }}</div>
                <abbr v-if="buildCommit" :title="buildCommit" class="cursor-help">{{ buildCommit.slice(0, 7) }}</abbr>
                <a href="https://github.com/KMI-IRM/wowbe" target="_blank" class="flex hover:underline">
                    <FolderGit2 class="h-4" />
                    GitHub
                </a>
            </div>
        </div>
    </div>
</template>
