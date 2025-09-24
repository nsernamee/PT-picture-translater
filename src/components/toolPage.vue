<script setup lang="js">
import { UploadFilled } from '@element-plus/icons-vue'

// // 使用这个函数
// const canvas = document.getElementsByClassName("tool-page")[0];
// const newImageData = manualBilinearInterpolation(canvas, 800, 600);

// // 将处理后的图像数据放回canvas
// const ctx = canvas.getContext('2d');
// ctx.putImageData(newImageData, 0, 0);

// 手动实现双线性插值
function manualBilinearInterpolation(canvas, newWidth, newHeight) {
    const ctx = canvas.getContext('2d');
    const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
    const newImageData = ctx.createImageData(newWidth, newHeight);
    
    const xRatio = canvas.width / newWidth;
    const yRatio = canvas.height / newHeight;
    
    for (let y = 0; y < newHeight; y++) {
        for (let x = 0; x < newWidth; x++) {
            const srcX = x * xRatio;
            const srcY = y * yRatio;
            
            const x1 = Math.floor(srcX);
            const y1 = Math.floor(srcY);
            const x2 = Math.min(x1 + 1, canvas.width - 1);
            const y2 = Math.min(y1 + 1, canvas.height - 1);
            
            const dx = srcX - x1;
            const dy = srcY - y1;
            
            for (let c = 0; c < 4; c++) { // RGBA四个通道
                const idx1 = (y1 * canvas.width + x1) * 4 + c;
                const idx2 = (y1 * canvas.width + x2) * 4 + c;
                const idx3 = (y2 * canvas.width + x1) * 4 + c;
                const idx4 = (y2 * canvas.width + x2) * 4 + c;
                
                const p11 = imageData.data[idx1];
                const p12 = imageData.data[idx2];
                const p21 = imageData.data[idx3];
                const p22 = imageData.data[idx4];
                
                const value = p11 * (1-dx) * (1-dy) + 
                             p12 * dx * (1-dy) + 
                             p21 * (1-dx) * dy + 
                             p22 * dx * dy;
                
                const newIdx = (y * newWidth + x) * 4 + c;
                newImageData.data[newIdx] = Math.round(value);
            }
        }
    }
    
    return newImageData;
}

</script>

<template>
    <div class="tool-page">
        <el-upload
            class="upload-demo"
            drag
            action="https://run.mocky.io/v3/9d059bf9-4660-45f2-925d-ce80ad6c4d15"
            multiple
        >
            <el-icon class="el-icon--upload"><upload-filled /></el-icon>
            <div class="el-upload__text">
            Drop file here or <em>click to upload</em>
            </div>
            <template #tip>
            <div class="el-upload__tip">
                jpg/png files with a size less than 500kb
            </div>
            </template>
        </el-upload>
        <el-button type="primary">Primary Button</el-button>
        <canvas class="tool-page" width="400" height="300">

        </canvas>
    </div>

</template>

<style scoped>
.tool-page {
    width: 600px;
    height: 300px;
    margin: 300px auto;
}

</style>