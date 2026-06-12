<template>
  <div>
    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 mb-6">
      <h1 class="text-xl sm:text-2xl font-bold text-slate-800">分类管理</h1>
      <el-button type="primary" @click="openDialog()">添加分类</el-button>
    </div>

    <div class="bg-white rounded-xl shadow-sm border border-slate-100 overflow-x-auto">
      <el-table :data="categories" stripe @row-dragstart="handleDragStart" @row-dragend="handleDragEnd" row-key="id" draggable>
        <el-table-column prop="id" label="ID" width="60" />
        <el-table-column width="40" align="center">
          <template #default>
            <svg class="w-4 h-4 text-slate-400 cursor-move" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 8h16M4 16h16" />
            </svg>
          </template>
        </el-table-column>
        <el-table-column label="名称">
          <template #default="{ row }">
            <span :style="{ paddingLeft: `${(row.level || 0) * 20}px` }">
              <span v-if="row.level > 0">└── </span>{{ row.name }}
            </span>
          </template>
        </el-table-column>
        <el-table-column prop="slug" label="Slug" width="120" />
        <el-table-column prop="parentId" label="父分类" width="80">
          <template #default="{ row }">
            {{ row.parentId ? '是' : '否' }}
          </template>
        </el-table-column>
        <el-table-column prop="sortOrder" label="排序" width="80" />
        <el-table-column label="网站数量" width="100">
          <template #default="{ row }">
            {{ row._count?.sites || 0 }}
          </template>
        </el-table-column>
        <el-table-column label="操作" width="140" fixed="right">
          <template #default="{ row }">
            <el-button size="small" @click="openDialog(row)">编辑</el-button>
            <el-button size="small" type="danger" @click="handleDelete(row)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <el-dialog
      v-model="dialogVisible"
      :title="isEdit ? '编辑分类' : '添加分类'"
      width="90vw sm:w-[500px]"
      class="!max-w-full sm:!max-w-[500px]"
    >
      <el-form ref="formRef" :model="form" :rules="rules" label-width="80px">
        <el-form-item label="名称" prop="name">
          <el-input v-model="form.name" placeholder="请输入分类名称" />
        </el-form-item>
        <el-form-item label="Slug" prop="slug">
          <el-input v-model="form.slug" placeholder="请输入 slug" />
        </el-form-item>
        <el-form-item label="父分类">
          <el-select v-model="form.parentId" placeholder="选择父分类（顶级分类请留空）" clearable>
            <el-option
              v-for="cat in parentCategories"
              :key="cat.id"
              :label="cat.name"
              :value="cat.id"
            />
          </el-select>
        </el-form-item>
        <el-form-item label="排序" prop="sortOrder">
          <el-input-number v-model="form.sortOrder" :min="0" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" :loading="loading" @click="handleSubmit">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import { categoryApi } from '../api/categories'

const categories = ref([])
const dialogVisible = ref(false)
const loading = ref(false)
const isEdit = ref(false)
const editingId = ref(null)
const formRef = ref(null)

const form = ref({
  name: '',
  slug: '',
  parentId: null,
  sortOrder: 0
})

const rules = {
  name: [{ required: true, message: '请输入分类名称', trigger: 'blur' }],
  slug: [
    { required: true, message: '请输入 slug', trigger: 'blur' },
    { pattern: /^[a-z0-9-]+$/, message: 'Slug 只能包含小写字母、数字和连字符', trigger: 'blur' }
  ]
}

const parentCategories = computed(() => {
  return categories.value.filter(cat => !cat.parentId && (!isEdit.value || cat.id !== editingId.value))
})

function buildTree(cats, parentId = null, level = 0) {
  const result = []
  const children = cats.filter(c => c.parentId === parentId)
  children.forEach(child => {
    result.push({ ...child, level })
    result.push(...buildTree(cats, child.id, level + 1))
  })
  return result
}

function openDialog(row = null) {
  if (row) {
    isEdit.value = true
    editingId.value = row.id
    form.value = {
      name: row.name,
      slug: row.slug,
      parentId: row.parentId || null,
      sortOrder: row.sortOrder
    }
  } else {
    isEdit.value = false
    editingId.value = null
    form.value = {
      name: '',
      slug: '',
      parentId: null,
      sortOrder: 0
    }
  }
  dialogVisible.value = true
}

async function handleSubmit() {
  if (!formRef.value) return

  await formRef.value.validate(async (valid) => {
    if (!valid) return

    loading.value = true

    try {
      if (isEdit.value) {
        await categoryApi.update(editingId.value, form.value)
        ElMessage.success('分类更新成功')
      } else {
        await categoryApi.create(form.value)
        ElMessage.success('分类创建成功')
      }

      dialogVisible.value = false
      fetchCategories()
    } catch (err) {
      ElMessage.error(err.response?.data?.error || '操作失败')
    } finally {
      loading.value = false
    }
  })
}

async function handleDelete(row) {
  try {
    await ElMessageBox.confirm(
      `确定要删除分类 "${row.name}" 吗？该操作将同时删除该分类下的所有子分类和网站。`,
      '确认删除',
      { type: 'warning' }
    )

    await categoryApi.delete(row.id)
    ElMessage.success('删除成功')
    fetchCategories()
  } catch (err) {
    if (err !== 'cancel') {
      ElMessage.error(err.response?.data?.error || '删除失败')
    }
  }
}

let draggedRow = null

function handleDragStart(row) {
  draggedRow = row
}

async function handleDragEnd() {
  if (!draggedRow) return
  
  const items = categories.value.map((cat, index) => ({
    id: cat.id,
    sortOrder: index
  }))
  
  try {
    await categoryApi.reorder(items)
    ElMessage.success('排序已保存')
    fetchCategories()
  } catch (err) {
    ElMessage.error('排序保存失败')
  }
  
  draggedRow = null
}

async function fetchCategories() {
  try {
    const res = await categoryApi.getAll()
    categories.value = buildTree(res.data)
  } catch (err) {
    ElMessage.error('获取分类列表失败')
  }
}

onMounted(fetchCategories)
</script>
