<template>
  <div class="page">
    <div class="page-header">
      <div class="page-title-text">{{ tr("控制板管理") }}</div>
      <el-button type="primary" :icon="Plus" @click="openAdd">{{ tr("添加控制板") }}</el-button>
    </div>

    <div class="panel">
      <el-table :data="pagedList" v-loading="loading" stripe>
        <el-table-column prop="id"   label="ID"   width="70" />
        <el-table-column :label='tr("名称")' min-width="160">
          <template #default="{ row }">{{ boardNameLabel(row.name) }}</template>
        </el-table-column>
        <el-table-column :label='tr("状态")' width="100">
          <template #default="{ row }">
            <el-tag size="small" :type="row.status === 1 ? 'success' : 'info'" effect="plain">
              {{ row.status === 1 ? tr("启用") : tr("禁用") }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column :label='tr("操作")' width="120" fixed="right">
          <template #default="{ row }">
            <el-button size="small" link type="primary" @click="openEdit(row)">{{ tr("编辑") }}</el-button>
            <el-button size="small" link type="danger"  @click="handleDelete(row)">{{ tr("删除") }}</el-button>
          </template>
        </el-table-column>
      </el-table>
      <div class="pagination-wrap">
        <el-pagination
          v-model:current-page="currentPage"
          v-model:page-size="pageSize"
          :page-sizes="[10, 20, 50]"
          :total="list.length"
          layout="total, sizes, prev, pager, next"
          small
          background
        />
      </div>
    </div>

    <el-dialog v-model="dialogVisible" :title="isEdit ? tr(&quot;编辑控制板&quot;) : tr(&quot;添加控制板&quot;)" width="420px" align-center>
      <el-form ref="formRef" :model="form" :rules="rules" label-width="70px">
        <el-form-item :label='tr("名称")' prop="name">
          <el-input v-model="form.name" :placeholder='tr("控制板名称")' />
        </el-form-item>
        <el-form-item :label='tr("状态")'>
          <el-switch v-model="form.status" :active-value="1" :inactive-value="0" :active-text='tr("启用")' :inactive-text='tr("禁用")' />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">{{ tr("取消") }}</el-button>
        <el-button type="primary" :loading="saving" @click="handleSave">{{ tr("保存") }}</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { useI18n } from '@/locales'
const { t: tr, language: uiLanguage } = useI18n()

import { ref, computed, onMounted } from 'vue'
import { listBoards, createBoard, updateBoard, deleteBoard } from '@/api/board'
import { ElMessageBox, ElMessage } from 'element-plus'
import { Plus } from '@element-plus/icons-vue'

const list    = ref([])
const loading = ref(false)
const saving  = ref(false)
const currentPage = ref(1)
const pageSize    = ref(10)
const pagedList   = computed(() => {
  const start = (currentPage.value - 1) * pageSize.value
  return list.value.slice(start, start + pageSize.value)
})
const dialogVisible = ref(false)
const isEdit  = ref(false)
const formRef = ref()
const form    = ref({ name: '', status: 1 })
const rules   = { name: [{ required: true, get message() { return tr("请输入名称") } }] }
const boardNameLabel = (name) => {
  const text = String(name || '')
  if (!text) return '—'
  if (uiLanguage.value === 'en-US') {
    return text.replace(/^主控板-(.+)$/, (_, suffix) => `${tr("主控板")} ${suffix}`)
  }
  return text
}

async function load() {
  loading.value = true
  try {
    const res = await listBoards()
    list.value = res?.list ?? res ?? []
  } finally { loading.value = false }
}

function openAdd() {
  isEdit.value = false
  form.value = { name: '', status: 1 }
  dialogVisible.value = true
}
function openEdit(row) {
  isEdit.value = true
  form.value = { ...row }
  dialogVisible.value = true
}

async function handleSave() {
  await formRef.value.validate()
  saving.value = true
  try {
    isEdit.value ? await updateBoard(form.value.id, form.value) : await createBoard(form.value)
    ElMessage.success(tr("保存成功"))
    dialogVisible.value = false
    await load()
  } finally { saving.value = false }
}

async function handleDelete(row) {
  await ElMessageBox.confirm(tr("确定删除控制板「{0}」？", { "0": boardNameLabel(row.name) }), tr("删除确认"), {
    confirmButtonText: tr("common.confirm"),
    cancelButtonText: tr("common.cancel"),
    type: 'warning'
  })
  await deleteBoard(row.id)
  ElMessage.success(tr("已删除"))
  await load()
}

onMounted(load)
</script>

<style scoped>
.pagination-wrap { display: flex; justify-content: flex-end; padding: 12px 0 4px; }
</style>
