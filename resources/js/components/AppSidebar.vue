<script setup lang="ts">
import NavFooter from '@/components/NavFooter.vue';
import NavMain from '@/components/NavMain.vue';
import NavUser from '@/components/NavUser.vue';
import { Sidebar, SidebarContent, SidebarFooter, SidebarHeader, SidebarMenu, SidebarMenuButton, SidebarMenuItem } from '@/components/ui/sidebar';
import { type NavItem } from '@/types';
import { Link } from '@inertiajs/vue3';
import { trans } from 'laravel-vue-i18n';
import { CirclePlus, FolderGit2, LayoutGrid } from 'lucide-vue-next';
import { computed } from 'vue';
import AppLogo from './AppLogo.vue';

const mainNavItems = computed<NavItem[]>(() => [
    {
        title: trans('menu.sidebar.dashboard'),
        href: route('dashboard'),
        icon: LayoutGrid,
    },
    {
        title: trans('menu.sidebar.register_site'),
        href: route('site.create'),
        icon: CirclePlus,
    },
]);

const footerNavItems: NavItem[] = [];

const buildCommit = import.meta.env.VITE_BUILD_COMMIT;
const buildTag = import.meta.env.VITE_BUILD_TAG;
</script>

<template>
    <Sidebar collapsible="icon" variant="inset">
        <SidebarHeader>
            <SidebarMenu>
                <SidebarMenuItem>
                    <SidebarMenuButton size="lg" as-child>
                        <Link :href="route('dashboard')">
                            <AppLogo />
                        </Link>
                    </SidebarMenuButton>
                </SidebarMenuItem>
            </SidebarMenu>
        </SidebarHeader>

        <SidebarContent>
            <NavMain :items="mainNavItems" />
        </SidebarContent>

        <SidebarFooter>
            <NavFooter :items="footerNavItems" />
            <NavUser />
        </SidebarFooter>

        <div class="text-muted-foreground flex justify-center gap-4 divide-x-3 divide-dashed text-xs group-data-[collapsible=icon]:hidden">
            <div v-if="buildTag">{{ buildTag }}</div>
            <abbr v-if="buildCommit" :title="buildCommit" class="cursor-help">{{ buildCommit.slice(0, 7) }}</abbr>
            <a href="https://github.com/KMI-IRM/wowbe" target="_blank" class="flex hover:underline">
                <FolderGit2 class="h-4" />
                GitHub
            </a>
        </div>
    </Sidebar>
    <slot />
</template>
