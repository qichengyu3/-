<template>
  <div class="max-w-2xl mx-auto">
    <div class="bg-white rounded-lg shadow-sm border border-slate-200 p-4 sm:p-6">
      <h2 class="text-lg font-semibold text-slate-800 mb-6">系统设置</h2>
      
      <div class="space-y-6">
        <div>
          <label class="block text-sm font-medium text-slate-700 mb-2">网站名称</label>
          <el-input
            v-model="settings.siteName"
            placeholder="请输入网站名称"
            class="w-full"
          />
        </div>

        <div>
          <label class="block text-sm font-medium text-slate-700 mb-2">网站Logo</label>
          <div class="flex flex-col sm:flex-row items-start sm:items-center gap-4">
            <div class="relative">
              <div 
                class="w-20 h-20 rounded-lg border-2 border-dashed border-slate-300 flex items-center justify-center overflow-hidden bg-slate-50 cursor-pointer"
                @click="triggerLogoUpload"
              >
                <img 
                  v-if="settings.logo" 
                  :src="getImageUrl(settings.logo)" 
                  alt="Logo"
                  class="w-full h-full object-contain"
                />
                <span v-else class="text-slate-400 text-sm text-center px-2">点击上传</span>
              </div>
              <input 
                ref="logoInput"
                type="file" 
                accept="image/*" 
                class="hidden"
                @change="handleLogoUpload"
              />
            </div>
            <div class="flex-1">
              <p class="text-sm text-slate-500">支持 JPG、PNG、SVG 格式</p>
              <button 
                v-if="settings.logo"
                @click="removeLogo"
                class="mt-2 text-sm text-red-500 hover:text-red-600"
              >
                移除Logo
              </button>
            </div>
          </div>
        </div>

        <div>
          <label class="block text-sm font-medium text-slate-700 mb-2">副标题</label>
          <el-input
            v-model="settings.siteSubtitle"
            placeholder="请输入网站副标题（可选）"
            class="w-full"
          />
        </div>

        <div>
          <label class="block text-sm font-medium text-slate-700 mb-2">Banner 标题</label>
          <el-input
            v-model="settings.bannerTitle"
            placeholder="请输入 Banner 显示的文字（可选）"
            class="w-full"
          />
        </div>

        <div>
          <label class="block text-sm font-medium text-slate-700 mb-2">Banner 图片</label>
          <div class="flex flex-col sm:flex-row items-start sm:items-center gap-4">
            <div class="relative">
              <div 
                class="w-full sm:w-40 h-24 rounded-lg border-2 border-dashed border-slate-300 flex items-center justify-center overflow-hidden bg-slate-50 cursor-pointer"
                @click="triggerBannerUpload"
              >
                <img 
                  v-if="settings.bannerImage" 
                  :src="getImageUrl(settings.bannerImage)" 
                  alt="Banner"
                  class="w-full h-full object-cover"
                />
                <span v-else class="text-slate-400 text-sm text-center px-2">点击上传</span>
              </div>
              <input 
                ref="bannerInput"
                type="file" 
                accept="image/*" 
                class="hidden"
                @change="handleBannerUpload"
              />
            </div>
            <div class="flex-1">
              <p class="text-sm text-slate-500">支持 JPG、PNG 格式，建议尺寸 1920x500</p>
              <button 
                v-if="settings.bannerImage"
                @click="removeBanner"
                class="mt-2 text-sm text-red-500 hover:text-red-600"
              >
                移除Banner图片
              </button>
            </div>
          </div>
        </div>

        <div class="border-t border-slate-100 pt-6 mt-6">
          <div class="flex items-center justify-between mb-4">
            <label class="block text-sm font-medium text-slate-700">公告轮播</label>
            <el-button type="primary" size="small" @click="addAnnouncement">添加公告</el-button>
          </div>
          <div class="space-y-3">
            <div
              v-for="(item, index) in announcements"
              :key="index"
              class="flex items-start gap-3 p-3 bg-slate-50 rounded-lg"
            >
              <div class="flex-1 space-y-2">
                <el-input
                  v-model="item.text"
                  placeholder="请输入公告内容"
                  size="small"
                />
                <el-input
                  v-model="item.url"
                  placeholder="点击跳转链接（可选）"
                  size="small"
                />
              </div>
              <el-button
                type="danger"
                size="small"
                :icon="Delete"
                @click="removeAnnouncement(index)"
                circle
              />
            </div>
            <p v-if="announcements.length === 0" class="text-sm text-slate-400 text-center py-4">
              暂无公告，点击"添加公告"创建
            </p>
          </div>
        </div>
      </div>

      <div class="mt-8 flex flex-col sm:flex-row justify-end gap-3">
        <el-button @click="resetSettings">重置</el-button>
        <el-button type="primary" @click="saveSettings">保存设置</el-button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { ElMessage } from 'element-plus'
import { Delete } from '@element-plus/icons-vue'
import { settingsApi } from '../api/settings'
import { getImageUrl } from '../composables/useSettings'

const logoInput = ref(null)
const bannerInput = ref(null)
const settings = reactive({
  siteName: 'TabHub',
  siteSubtitle: '',
  logo: '',
  bannerImage: '',
  bannerTitle: ''
})
const announcements = ref([])

const originalSettings = reactive({})

onMounted(async () => {
  await loadSettings()
})

async function loadSettings() {
  try {
    const res = await settingsApi.getAll()
    Object.assign(settings, res.data)
    Object.assign(originalSettings, res.data)
    if (res.data.announcements) {
      try {
        announcements.value = JSON.parse(res.data.announcements)
      } catch {
        announcements.value = []
      }
    } else {
      announcements.value = []
    }
  } catch (err) {
    console.log('No settings found, using defaults')
  }
}

function addAnnouncement() {
  announcements.value.push({ text: '', url: '' })
}

function removeAnnouncement(index) {
  announcements.value.splice(index, 1)
}

function triggerLogoUpload() {
  logoInput.value?.click()
}

async function handleLogoUpload(event) {
  const file = event.target.files?.[0]
  if (!file) return

  const maxSize = 500 * 1024
  if (file.size > maxSize) {
    ElMessage.error('图片大小不能超过 500KB')
    return
  }

  const formData = new FormData()
  formData.append('file', file)

  try {
    const res = await fetch('http://localhost:3001/api/upload', {
      method: 'POST',
      body: formData
    })
    const data = await res.json()
    if (data.url) {
      settings.logo = data.url
    } else {
      ElMessage.error(data.error || '上传失败')
    }
  } catch (err) {
    ElMessage.error('上传失败')
  }
}

function removeLogo() {
  settings.logo = ''
  if (logoInput.value) {
    logoInput.value.value = ''
  }
}

function triggerBannerUpload() {
  bannerInput.value?.click()
}

async function handleBannerUpload(event) {
  const file = event.target.files?.[0]
  if (!file) return

  const maxSize = 2 * 1024 * 1024
  if (file.size > maxSize) {
    ElMessage.error('图片大小不能超过 2MB')
    return
  }

  const formData = new FormData()
  formData.append('file', file)

  try {
    const res = await fetch('http://localhost:3001/api/upload', {
      method: 'POST',
      body: formData
    })
    const data = await res.json()
    if (data.url) {
      settings.bannerImage = data.url
    } else {
      ElMessage.error(data.error || '上传失败')
    }
  } catch (err) {
    ElMessage.error('上传失败')
  }
}

function removeBanner() {
  settings.bannerImage = ''
  if (bannerInput.value) {
    bannerInput.value.value = ''
  }
}

function resetSettings() {
  Object.assign(settings, originalSettings)
  if (logoInput.value) {
    logoInput.value.value = ''
  }
  ElMessage.info('已重置为原始设置')
}

async function saveSettings() {
  try {
    for (const key of Object.keys(settings)) {
      if (settings[key] !== undefined && settings[key] !== null) {
        await settingsApi.save(key, settings[key])
      }
    }
    await settingsApi.save('announcements', JSON.stringify(announcements.value))
    Object.assign(originalSettings, settings)
    ElMessage.success('设置保存成功')
  } catch (err) {
    ElMessage.error('保存失败')
  }
}
</script>
