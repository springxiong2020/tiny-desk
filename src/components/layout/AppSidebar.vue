<script setup lang="ts">
import { computed, ref } from "vue";
import {
  LayoutGrid,
  DatabaseBackup,
  X,
  PanelLeftClose,
  PanelLeftOpen,
} from "lucide-vue-next";
import { tools } from "../../app/router";

const props = defineProps<{
  menuOpen: boolean;
  narrow: boolean;
  collapsed: boolean;
}>();
const emit = defineEmits<{ close: []; toggleCollapse: [] }>();
const element = ref<HTMLElement | null>(null);
const logoUrl = `${import.meta.env.BASE_URL}logo.svg`;
const collapsedView = computed(() => props.collapsed && !props.narrow);
defineExpose({ element });
</script>

<template>
  <aside
    ref="element"
    :inert="narrow && !menuOpen"
    class="sidebar"
    :class="{ open: menuOpen, collapsed: collapsedView }"
    aria-label="主导航"
  >
    <div class="sidebar-top">
      <RouterLink
        class="brand"
        to="/"
        :aria-label="collapsedView ? '小桌首页' : undefined"
        :title="collapsedView ? '小桌首页' : undefined"
      >
        <span class="brand-symbol">
          <img :src="logoUrl" width="40" height="40" alt="" />
        </span>
        <span class="brand-text"><strong>小桌</strong><small>TinyDesk</small></span>
      </RouterLink>
      <button
        class="sidebar-toggle icon-button"
        :aria-label="collapsedView ? '展开侧边栏' : '折叠侧边栏'"
        :title="collapsedView ? '展开侧边栏' : '折叠侧边栏'"
        :aria-expanded="!collapsedView"
        aria-controls="primary-navigation"
        @click="emit('toggleCollapse')"
      >
        <PanelLeftOpen v-if="collapsedView" :size="18" />
        <PanelLeftClose v-else :size="18" />
      </button>
    </div>

    <button
      class="mobile-close icon-button"
      aria-label="关闭导航"
      @click="emit('close')"
    >
      <X :size="20" />
    </button>

    <nav id="primary-navigation" class="main-nav">
      <RouterLink
        class="nav-item"
        to="/"
        exact-active-class="selected"
        :aria-label="collapsedView ? '工作台' : undefined"
        :title="collapsedView ? '工作台' : undefined"
      >
        <LayoutGrid :size="19" /><span class="nav-label">工作台</span>
      </RouterLink>
      <p class="nav-caption">工具列表</p>
      <RouterLink
        v-for="tool in tools"
        :key="tool.id"
        class="nav-item"
        :to="tool.path"
        active-class="selected"
        :aria-label="collapsedView ? tool.name : undefined"
        :title="collapsedView ? tool.name : undefined"
      >
        <component :is="tool.icon" :size="19" /><span class="nav-label">{{
          tool.name
        }}</span>
      </RouterLink>
    </nav>

    <div class="sidebar-bottom">
      <RouterLink
        class="nav-item"
        to="/backup"
        active-class="selected"
        :aria-label="collapsedView ? '备份与恢复' : undefined"
        :title="collapsedView ? '备份与恢复' : undefined"
      >
        <DatabaseBackup :size="19" /><span class="nav-label">备份与恢复</span>
      </RouterLink>
    </div>
  </aside>
</template>
