<template>
  <div class="component-panel">
    <div class="panel-title">组件库</div>
    <el-collapse v-model="activeNames">
      <el-collapse-item title="基础组件" name="base">
        <div class="comp-list">
          <div class="comp-item" draggable="true" @dragstart="onDrag($event, 'text')">
            <el-icon><Document /></el-icon>
            <span>文本</span>
          </div>
          <div class="comp-item" draggable="true" @dragstart="onDrag($event, 'image')">
            <el-icon><Picture /></el-icon>
            <span>图片</span>
          </div>
          <div class="comp-item" draggable="true" @dragstart="onDrag($event, 'rect')">
            <el-icon><FullScreen /></el-icon>
            <span>矩形</span>
          </div>
        </div>
      </el-collapse-item>
      <el-collapse-item title="图表组件" name="chart">
        <div class="comp-list">
          <div class="comp-item" draggable="true" @dragstart="onDrag($event, 'chart-line')">
            <el-icon><TrendCharts /></el-icon>
            <span>折线图</span>
          </div>
          <div class="comp-item" draggable="true" @dragstart="onDrag($event, 'chart-bar')">
            <el-icon><Histogram /></el-icon>
            <span>柱状图</span>
          </div>
          <div class="comp-item" draggable="true" @dragstart="onDrag($event, 'chart-pie')">
            <el-icon><PieChart /></el-icon>
            <span>饼图</span>
          </div>
        </div>
      </el-collapse-item>
      <el-collapse-item title="信息组件" name="info">
        <div class="comp-list">
          <div class="comp-item" draggable="true" @dragstart="onDrag($event, 'number')">
            <el-icon><Rank /></el-icon>
            <span>数字翻牌</span>
          </div>
          <div class="comp-item" draggable="true" @dragstart="onDrag($event, 'clock')">
            <el-icon><Timer /></el-icon>
            <span>实时时钟</span>
          </div>
        </div>
      </el-collapse-item>
      <el-collapse-item title="装饰组件" name="decorator">
        <div class="comp-list">
          <div class="comp-item" draggable="true" @dragstart="onDrag($event, 'border')">
            <el-icon><Grid /></el-icon>
            <span>边框框</span>
          </div>
        </div>
      </el-collapse-item>
    </el-collapse>

    <div class="panel-title layer-title">
      <span>图层</span>
      <span class="layer-count">{{ filteredWidgets.length }}/{{ store.widgets.length }}</span>
    </div>

    <div class="layer-filters">
      <el-input
        v-model="searchKeyword"
        size="small"
        placeholder="搜索组件名称..."
        clearable
        class="search-input"
      >
        <template #prefix>
          <el-icon><Search /></el-icon>
        </template>
      </el-input>
      <el-select
        v-model="filterType"
        size="small"
        placeholder="按类型筛选"
        clearable
        class="filter-select"
      >
        <el-option
          v-for="(label, value) in store.typeNameMap"
          :key="value"
          :label="label"
          :value="value"
        />
      </el-select>
    </div>

    <div class="layer-list">
      <div
        v-for="w in filteredWidgets"
        :key="w.id"
        class="layer-item"
        :class="{ active: store.selectedIds.includes(w.id), hidden: !w.visible }"
        @click="onLayerClick(w.id, $event)"
      >
        <el-icon size="12"><component :is="iconMap[w.type] || Document" /></el-icon>
        <template v-if="editingId === w.id">
          <input
            ref="editInputRef"
            v-model="editName"
            class="layer-name-input"
            @blur="commitEdit(w)"
            @keyup.enter="commitEdit(w)"
            @keyup.esc="cancelEdit"
            @click.stop
          />
        </template>
        <span v-else class="layer-name" @dblclick.stop="startEdit(w)">
          <span v-if="!searchKeyword">{{ w.name || w.type }}</span>
          <span v-else v-html="highlightText(w.name || w.type, searchKeyword)"></span>
        </span>
        <span class="layer-actions">
          <el-icon size="12" title="定位" @click.stop="locateWidget(w)"><Aim /></el-icon>
          <el-icon size="12" @click.stop="toggleVisible(w)"><View v-if="w.visible" /><Hide v-else /></el-icon>
          <el-icon size="12" @click.stop="store.removeWidget(w.id)"><Close /></el-icon>
        </span>
      </div>
      <div v-if="filteredWidgets.length === 0" class="layer-empty">
        {{ store.widgets.length === 0 ? '暂无图层' : '无匹配结果' }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, nextTick } from 'vue'
import { useEditorStore } from '../stores/editor.js'
import {
  Document, Picture, FullScreen, TrendCharts, Histogram, PieChart,
  Rank, Timer, Grid, View, Hide, Close, Search, Aim
} from '@element-plus/icons-vue'

const store = useEditorStore()
const activeNames = ref(['base', 'chart'])
const searchKeyword = ref('')
const filterType = ref('')
const editingId = ref(null)
const editName = ref('')
const editInputRef = ref(null)

const sortedWidgets = computed(() => [...store.widgets].sort((a, b) => b.zIndex - a.zIndex))

const filteredWidgets = computed(() => {
  let list = sortedWidgets.value
  if (filterType.value) {
    list = list.filter(w => w.type === filterType.value)
  }
  if (searchKeyword.value.trim()) {
    const kw = searchKeyword.value.trim().toLowerCase()
    list = list.filter(w => {
      const name = (w.name || w.type).toLowerCase()
      const typeName = (store.typeNameMap[w.type] || '').toLowerCase()
      return name.includes(kw) || typeName.includes(kw) || w.type.toLowerCase().includes(kw)
    })
  }
  return list
})

const iconMap = {
  text: Document,
  image: Picture,
  rect: FullScreen,
  'chart-line': TrendCharts,
  'chart-bar': Histogram,
  'chart-pie': PieChart,
  number: Rank,
  clock: Timer,
  border: Grid
}

function onDrag(e, type) {
  e.dataTransfer.setData('type', type)
}

function toggleVisible(w) {
  store.updateWidget(w.id, { visible: !w.visible })
}

function onLayerClick(id, e) {
  if (e.ctrlKey || e.metaKey) {
    store.selectWidget(id, true)
    store.flashWidget(id)
  } else {
    store.focusWidget(id)
  }
}

function locateWidget(w) {
  store.focusWidget(w.id)
}

function startEdit(w) {
  editingId.value = w.id
  editName.value = w.name || w.type
  nextTick(() => {
    editInputRef.value && editInputRef.value.focus()
    editInputRef.value && editInputRef.value.select()
  })
}

function commitEdit(w) {
  const name = editName.value.trim()
  if (name) {
    store.updateWidget(w.id, { name })
  }
  editingId.value = null
}

function cancelEdit() {
  editingId.value = null
}

function highlightText(text, keyword) {
  if (!keyword) return text
  const reg = new RegExp(`(${keyword.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')})`, 'ig')
  return text.replace(reg, '<span class="hl">$1</span>')
}
</script>

<style scoped>
.component-panel {
  width: 220px;
  background: #141e2e;
  border-right: 1px solid #2a3b4d;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.panel-title {
  padding: 10px 12px;
  font-size: 13px;
  font-weight: bold;
  color: #ccddee;
  border-bottom: 1px solid #2a3b4d;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.layer-title {
  margin-top: 12px;
}
.layer-count {
  font-size: 11px;
  font-weight: normal;
  color: #667788;
}
.layer-filters {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 8px;
  border-bottom: 1px solid #2a3b4d;
}
.search-input :deep(.el-input__wrapper),
.filter-select :deep(.el-input__wrapper) {
  background: #1b2838;
  box-shadow: 0 0 0 1px #2a3b4d inset;
}
.search-input :deep(.el-input__inner),
.filter-select :deep(.el-input__inner) {
  color: #ccddee;
}
.search-input :deep(.el-input__inner::placeholder) {
  color: #556677;
}
.comp-list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 8px;
  padding: 8px;
}
.comp-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 12px 4px;
  background: #1b2838;
  border: 1px solid #2a3b4d;
  border-radius: 4px;
  cursor: grab;
  font-size: 12px;
  color: #aabbcc;
  transition: all 0.2s;
}
.comp-item:hover {
  border-color: #409eff;
  color: #fff;
}
.comp-item .el-icon {
  font-size: 20px;
  margin-bottom: 6px;
}
.layer-list {
  flex: 1;
  overflow-y: auto;
  padding: 4px;
}
.layer-item {
  display: flex;
  align-items: center;
  padding: 6px 8px;
  margin-bottom: 2px;
  border-radius: 3px;
  cursor: pointer;
  font-size: 12px;
  color: #99aabb;
}
.layer-item:hover, .layer-item.active {
  background: #1f3a55;
  color: #fff;
}
.layer-item.hidden .layer-name {
  text-decoration: line-through;
  opacity: 0.5;
}
.layer-name {
  flex: 1;
  margin-left: 6px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.layer-name :deep(.hl) {
  color: #ffcc00;
  font-weight: bold;
  background: rgba(255, 204, 0, 0.15);
  padding: 0 2px;
  border-radius: 2px;
}
.layer-name-input {
  flex: 1;
  margin-left: 6px;
  background: #0d1b2a;
  border: 1px solid #409eff;
  color: #fff;
  font-size: 12px;
  padding: 2px 6px;
  border-radius: 3px;
  outline: none;
  width: 0;
  min-width: 0;
}
.layer-actions {
  display: flex;
  gap: 6px;
  opacity: 0;
  transition: opacity 0.2s;
}
.layer-item:hover .layer-actions {
  opacity: 1;
}
.layer-empty {
  padding: 24px 12px;
  text-align: center;
  font-size: 12px;
  color: #556677;
}
</style>
