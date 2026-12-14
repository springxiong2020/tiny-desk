<script setup lang="ts">
import { computed, nextTick, ref } from "vue";
import { ArrowLeft, FolderOpen, Globe2, Plus } from "lucide-vue-next";
import examples from "./sites.json";
import {
  CATALOG_STORAGE_KEY,
  normalizeCatalog,
  normalizeIcon,
  parseCatalogSettings,
  safeUrl,
  type Catalog,
  type Category,
  type Site,
} from "./sites";
import "./sites.css";

const catalog = ref<Catalog>({ categories: [], sites: [] });
const error = ref("");
const status = ref("");
const ready = ref(false);
let savedRaw: string | null;
try {
  savedRaw = localStorage.getItem(CATALOG_STORAGE_KEY);
  const settings = parseCatalogSettings(savedRaw);
  if (settings.mode === "local") {
    catalog.value = settings.catalog ?? normalizeCatalog(examples.data);
    ready.value = true;
  }
} catch {
  error.value = "无法读取本地目录，请检查浏览器存储或恢复全量备份";
}

const selectedId = ref(catalog.value.sites[0]?.category ?? catalog.value.categories[0]?.id ?? "");
const selected = computed(() => catalog.value.categories.find((category) => category.id === selectedId.value));
const categoryDraft = ref("");
const categoryEditId = ref("");
const categoryNameInput = ref<HTMLInputElement | null>(null);
const siteNameInput = ref<HTMLInputElement | null>(null);
const siteDraft = ref(emptySite());
const visibleSites = computed(() => catalog.value.sites.filter((site) => site.category === selectedId.value));

function emptySite(): Site {
  return { id: "", name: "", href: "", description: "", icon: "", category: selectedId.value };
}

function selectCategory(category: Category) {
  if (selectedId.value === category.id) return;
  selectedId.value = category.id;
  siteDraft.value = emptySite();
}

function editCategory(category: Category) {
  categoryEditId.value = category.id;
  categoryDraft.value = category.name;
  void nextTick(() => categoryNameInput.value?.focus());
}

function editSite(site: Site) {
  siteDraft.value = { ...site };
  void nextTick(() => siteNameInput.value?.focus());
}

function resetCategory() {
  categoryEditId.value = "";
  categoryDraft.value = "";
}

function newId() {
  return Array.from(crypto.getRandomValues(new Uint32Array(4)), (part) => part.toString(16).padStart(8, "0")).join("");
}

function save(next: Catalog, message: string) {
  error.value = "";
  status.value = "";
  try {
    if (localStorage.getItem(CATALOG_STORAGE_KEY) !== savedRaw) {
      error.value = "目录或模式已在其他页面更新，请刷新后再编辑";
      return false;
    }
    const normalized = normalizeCatalog(next);
    const raw = JSON.stringify({ mode: "local", catalog: normalized });
    localStorage.setItem(CATALOG_STORAGE_KEY, raw);
    savedRaw = raw;
    catalog.value = normalized;
    status.value = message;
    return true;
  } catch {
    error.value = "本地目录保存失败，请检查浏览器存储权限和空间";
    return false;
  }
}

function showError(message: string) {
  status.value = "";
  error.value = message;
}

function saveCategory() {
  const name = categoryDraft.value.trim();
  if (!name) return showError("请输入分类名称");
  if (catalog.value.categories.some((category) => category.id !== categoryEditId.value && category.name === name))
    return showError("已有同名分类");
  const editing = !!categoryEditId.value;
  const category = { id: categoryEditId.value || newId(), name };
  const categories = editing
    ? catalog.value.categories.map((item) => item.id === category.id ? category : item)
    : [...catalog.value.categories, category];
  if (save({ ...catalog.value, categories }, editing ? "分类已更新" : "分类已添加")) {
    resetCategory();
    if (!editing) selectCategory(category);
  }
}

function removeCategory(category: Category) {
  if (catalog.value.sites.some((site) => site.category === category.id))
    return showError("请先将该分类的网址移到其他分类或删除");
  if (!window.confirm(`删除分类“${category.name}”？`)) return;
  const categories = catalog.value.categories.filter((item) => item.id !== category.id);
  if (save({ ...catalog.value, categories }, "分类已删除")) {
    if (categoryEditId.value === category.id) resetCategory();
    if (selectedId.value === category.id) {
      selectedId.value = categories[0]?.id ?? "";
      siteDraft.value = emptySite();
    }
  }
}

function saveSite() {
  const name = siteDraft.value.name.trim();
  const href = safeUrl(siteDraft.value.href.trim());
  const rawIcon = siteDraft.value.icon.trim();
  const icon = normalizeIcon(rawIcon);
  if (!name) return showError("请输入网站名称");
  if (!href) return showError("请输入以 http:// 或 https:// 开头的完整网址");
  if (rawIcon && !icon) return showError("请输入有效的图标地址");
  const editing = !!siteDraft.value.id;
  const site = {
    ...siteDraft.value,
    id: siteDraft.value.id || newId(),
    name,
    href,
    icon,
    description: siteDraft.value.description.trim(),
  };
  const sites = editing
    ? catalog.value.sites.map((item) => item.id === site.id ? site : item)
    : [...catalog.value.sites, site];
  if (save({ ...catalog.value, sites }, editing ? "网址已更新" : "网址已添加")) {
    selectedId.value = site.category;
    siteDraft.value = emptySite();
  }
}

function removeSite(site: Site) {
  if (!window.confirm(`删除网址“${site.name}”？`)) return;
  const sites = catalog.value.sites.filter((item) => item.id !== site.id);
  if (save({ ...catalog.value, sites }, "网址已删除") && siteDraft.value.id === site.id)
    siteDraft.value = emptySite();
}
</script>

<template>
  <div class="page sites-page">
    <header class="page-heading sites-heading">
      <div>
        <div class="sites-title"><FolderOpen :size="27" /><h1>管理本地网址</h1></div>
        <p class="page-description">分类和网址保存在此浏览器中</p>
      </div>
      <RouterLink class="sites-button" :to="{ name: 'sites' }">
        <ArrowLeft :size="15" />返回网址导航
      </RouterLink>
    </header>
    <p v-if="error" class="sites-alert" role="alert">{{ error }}</p>
    <p v-if="status" class="manage-status" role="status">{{ status }}</p>
    <div v-if="ready" class="manage-layout">
      <section class="manage-section" aria-labelledby="manage-categories">
        <h2 id="manage-categories">网址分类</h2>
        <form class="manage-form" @submit.prevent="saveCategory">
          <label>{{ categoryEditId ? "修改分类名称" : "新分类名称" }}
            <input ref="categoryNameInput" v-model="categoryDraft" required />
          </label>
          <div class="sites-actions">
            <button class="sites-button primary" type="submit">
              <Plus v-if="!categoryEditId" :size="14" />
              {{ categoryEditId ? "保存分类" : "添加分类" }}
            </button>
            <button v-if="categoryEditId" class="sites-button" type="button" @click="resetCategory">取消</button>
          </div>
        </form>
        <ul class="manage-list">
          <li v-for="category in catalog.categories" :key="category.id" class="manage-category">
            <button
              type="button"
              class="manage-category-name"
              :aria-pressed="selectedId === category.id"
              @click="selectCategory(category)"
            >{{ category.name }}</button>
            <div class="sites-actions">
              <button type="button" class="sites-text-button" :aria-label="`编辑分类 ${category.name}`" @click="editCategory(category)">编辑</button>
              <button type="button" class="sites-text-button manage-delete" :aria-label="`删除分类 ${category.name}`" @click="removeCategory(category)">删除</button>
            </div>
          </li>
        </ul>
      </section>
      <section class="manage-section" aria-labelledby="manage-sites">
        <h2 id="manage-sites"><Globe2 :size="18" />{{ selected ? selected.name : "网址列表" }}</h2>
        <template v-if="selected">
          <form class="manage-form manage-site-form" @submit.prevent="saveSite">
            <label>网站名称<input ref="siteNameInput" v-model="siteDraft.name" required /></label>
            <label>所属分类
              <select v-model="siteDraft.category" required>
                <option v-for="category in catalog.categories" :key="category.id" :value="category.id">{{ category.name }}</option>
              </select>
            </label>
            <label class="manage-wide">网址<input v-model="siteDraft.href" type="url" placeholder="https://example.com" required /></label>
            <label>简介（可选）<input v-model="siteDraft.description" /></label>
            <label>图标地址（可选）<input v-model="siteDraft.icon" /></label>
            <div class="sites-actions manage-wide">
              <button class="sites-button primary" type="submit">
                <Plus v-if="!siteDraft.id" :size="14" />
                {{ siteDraft.id ? "保存网址" : "添加网址" }}
              </button>
              <button v-if="siteDraft.id" class="sites-button" type="button" @click="siteDraft = emptySite()">取消</button>
            </div>
          </form>
          <ul v-if="visibleSites.length" class="manage-list">
            <li v-for="site in visibleSites" :key="site.id" class="manage-site-row">
              <div class="manage-site-info">
                <strong>{{ site.name }}</strong>
                <a :href="site.href" target="_blank" rel="noopener noreferrer">{{ site.href }}</a>
              </div>
              <div class="sites-actions">
                <button type="button" class="sites-text-button" :aria-label="`编辑网址 ${site.name}`" @click="editSite(site)">编辑</button>
                <button type="button" class="sites-text-button manage-delete" :aria-label="`删除网址 ${site.name}`" @click="removeSite(site)">删除</button>
              </div>
            </li>
          </ul>
          <p v-else class="manage-hint">此分类还没有网址</p>
        </template>
        <p v-else class="manage-hint">添加一个分类后即可录入网址</p>
      </section>
    </div>
  </div>
</template>

<style scoped>
.manage-layout {
  display: grid;
  grid-template-columns: minmax(180px, 1fr) minmax(0, 2fr);
  align-items: start;
  gap: 18px;
}
.manage-section {
  min-width: 0;
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 18px;
  background: var(--surface);
}
.manage-section h2,
.manage-category,
.manage-site-row {
  display: flex;
  align-items: center;
  gap: 8px;
  overflow-wrap: anywhere;
}
.manage-category,
.manage-site-row {
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px solid var(--divider);
}
.manage-category .sites-actions,
.manage-site-row .sites-actions {
  flex: none;
}
.manage-form {
  display: grid;
  gap: 12px;
  margin-top: 16px;
}
.manage-site-form {
  grid-template-columns: repeat(2, minmax(0, 1fr));
}
.manage-wide {
  grid-column: 1 / -1;
}
.manage-form label {
  display: grid;
  gap: 5px;
  font-size: 13px;
  color: var(--ink-secondary);
}
.manage-form input,
.manage-form select {
  width: 100%;
  min-width: 0;
  padding: 8px 10px;
  border: 1px solid var(--border);
  border-radius: 7px;
  background: var(--surface-soft);
  color: var(--ink);
  font: inherit;
}
.manage-list {
  margin: 14px 0 0;
  padding: 0;
  list-style: none;
  border-top: 1px solid var(--divider);
}
.manage-category-name {
  border: 0;
  border-radius: 7px;
  background: transparent;
  color: var(--ink);
  padding: 5px 8px;
  overflow-wrap: anywhere;
  text-align: left;
}
.manage-category-name[aria-pressed="true"] {
  background: var(--blue-tint);
  color: var(--blue);
  font-weight: 600;
}
.manage-site-info {
  display: grid;
  gap: 2px;
  min-width: 0;
  font-size: 13px;
}
.manage-site-info a {
  color: var(--muted);
  font-size: 12px;
}
.manage-hint,
.manage-status {
  margin-top: 14px;
  color: var(--muted);
  font-size: 13px;
}
.manage-status {
  margin: 0 0 12px;
}
.manage-delete {
  color: var(--danger);
}
@media (max-width: 650px) {
  .manage-layout,
  .manage-site-form {
    grid-template-columns: minmax(0, 1fr);
  }
}
</style>
