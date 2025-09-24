<template>
  <div class="image-processor">
    <el-card>
      <template #header>
        <span>图片上传与处理</span>
      </template>
      
      <el-upload
        class="upload-demo"
        drag
        :auto-upload="false"
        :show-file-list="false"
        :on-change="handleImageSelect"
        accept="image/*"
      >
        <el-icon class="el-icon--upload"><upload-filled /></el-icon>
        <div class="el-upload__text">
          将图片拖到此处或<em>点击上传</em>
        </div>
        <template #tip>
          <div class="el-upload__tip">
            支持jpg/png格式的图片，且不超过20MB
          </div>
        </template>
      </el-upload>
      
      <div v-if="imageData.original" class="processing-section">
        <el-divider>图片处理</el-divider>
        
        <div class="size-controls">
          <el-form label-width="80px">
            <el-form-item label="宽度">
              <el-input-number 
                v-model="targetWidth" 
                :min="10" 
                :max="2000"
              />
            </el-form-item>
            <el-form-item label="高度">
              <el-input-number 
                v-model="targetHeight" 
                :min="10" 
                :max="2000"
              />
            </el-form-item>
          </el-form>
          
          <el-button 
            type="primary" 
            @click="processImage"
            :disabled="!imageData.original"
          >
            应用缩放
          </el-button>
        </div>
        
        <div class="image-preview">
          <div class="preview-item">
            <h3>原图 ({{ originalSize }})</h3>
            <img :src="imageData.original" :alt="originalSize" class="preview-img">
          </div>
          <div class="preview-item" v-if="imageData.processed">
            <h3>处理后 ({{ targetWidth }}×{{ targetHeight }})</h3>
            <img :src="imageData.processed" alt="处理后" class="preview-img">
          </div>
        </div>
        
        <div class="action-buttons" v-if="imageData.processed">
          <el-button type="success" @click="downloadImage">
            <el-icon><Download /></el-icon>
            下载处理后的图片
          </el-button>
        </div>
      </div>
    </el-card>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'
import { ElMessage } from 'element-plus'
import { UploadFilled, Download } from '@element-plus/icons-vue'

// 响应式数据
const targetWidth = ref(800)
const targetHeight = ref(600)
const originalImage = ref(null)

const imageData = reactive({
  original: '',
  processed: ''
})

// 计算属性：原图尺寸
const originalSize = computed(() => {
  if (!originalImage.value) return ''
  return `${originalImage.value.width}×${originalImage.value.height}`
})

// 处理图片选择
const handleImageSelect = (file) => {
  // 验证文件类型和大小
  if (!file.raw.type.startsWith('image/')) {
    ElMessage.error('请选择图片文件!')
    return
  }
  
  if (file.raw.size > 20 * 1024 * 1024) {
    ElMessage.error('图片大小不能超过20MB!')
    return
  }
  
  const reader = new FileReader()
  reader.onload = (e) => {
    imageData.original = e.target.result
    
    // 加载图片获取原始尺寸
    const img = new Image()
    img.onload = () => {
      originalImage.value = img
      // 自动设置目标尺寸为原图的一半
      targetWidth.value = Math.round(img.width / 2)
      targetHeight.value = Math.round(img.height / 2)
    }
    img.src = e.target.result
  }
  reader.readAsDataURL(file.raw)
}

// 处理图片
const processImage = () => {
  if (!imageData.original) return
  
  const img = new Image()
  img.onload = () => {
    const canvas = document.createElement('canvas')
    const ctx = canvas.getContext('2d')
    
    // 设置canvas尺寸
    canvas.width = targetWidth.value
    canvas.height = targetHeight.value
    
    // 设置高质量插值
    ctx.imageSmoothingEnabled = true
    ctx.imageSmoothingQuality = 'high'
    
    // 绘制缩放后的图片
    ctx.drawImage(img, 0, 0, targetWidth.value, targetHeight.value)
    
    // 获取处理后的图片数据
    imageData.processed = canvas.toDataURL('image/jpeg', 0.9)
    ElMessage.success('图片处理完成!')
  }
  img.src = imageData.original
}

// 下载图片
const downloadImage = () => {
  const link = document.createElement('a')
  link.download = `resized-${targetWidth.value}x${targetHeight.value}.jpg`
  link.href = imageData.processed
  link.click()
}
</script>

<style scoped>
.image-processor {
  max-width: 1000px;
  margin: 0 auto;
  padding: 20px;
}

.processing-section {
  margin-top: 20px;
}

.size-controls {
  display: flex;
  align-items: flex-end;
  gap: 20px;
  margin-bottom: 20px;
}

.image-preview {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.preview-item {
  flex: 1;
  min-width: 300px;
}

.preview-img {
  max-width: 100%;
  max-height: 400px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.action-buttons {
  margin-top: 20px;
  text-align: center;
}

:deep(.el-upload-dragger) {
  width: 100%;
}
</style>