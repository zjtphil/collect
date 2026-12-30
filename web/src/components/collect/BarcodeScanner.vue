<template>
  <div v-if="open" class="fixed inset-0 z-50 flex items-center justify-center bg-black/60 p-4" @click.self="close">
    <div class="surface rounded-2xl w-full max-w-md p-5 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-bold text-foreground">扫码录入</h3>
        <button type="button" class="text-sm text-muted-foreground hover:text-foreground" @click="close">关闭</button>
      </div>

      <div class="relative rounded-xl overflow-hidden bg-black aspect-[4/3] flex items-center justify-center">
        <video ref="videoRef" class="w-full h-full object-cover" playsinline muted autoplay></video>
        <div v-if="scanning" class="absolute inset-x-8 top-1/2 h-0.5 bg-brand-500/80"></div>
        <div v-if="error" class="absolute inset-0 flex flex-col items-center justify-center gap-2 px-5 text-center bg-black/75">
          <p class="text-sm text-white">{{ error }}</p>
          <p class="text-xs text-white/70">可以改用「从相册识别」，或手动输入</p>
        </div>
      </div>

      <input
        ref="albumInput"
        type="file"
        accept="image/*"
        class="hidden"
        @change="onPickImage"
      />

      <div class="flex flex-wrap gap-2">
        <button type="button" class="btn-secondary !px-4 !py-2 text-sm" @click="albumInput?.click()">
          从相册识别
        </button>
        <button type="button" class="btn-secondary !px-4 !py-2 text-sm" @click="close">取消</button>
      </div>
      <p class="text-xs text-muted-foreground">
        支持二维码与常见一维条码（EAN-13、UPC、Code 128、Code 39）。需 HTTPS 环境才能调用摄像头。
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { nextTick, onBeforeUnmount, ref, watch } from 'vue'
import { BrowserMultiFormatReader, type IScannerControls } from '@zxing/browser'
import { BarcodeFormat, DecodeHintType } from '@zxing/library'

const props = defineProps<{ open: boolean }>()
const emit = defineEmits<{
  close: []
  scan: [value: string]
}>()

const videoRef = ref<HTMLVideoElement | null>(null)
const albumInput = ref<HTMLInputElement | null>(null)
const scanning = ref(false)
const error = ref('')
let controls: IScannerControls | null = null

const hints = new Map<DecodeHintType, BarcodeFormat[]>([
  [DecodeHintType.POSSIBLE_FORMATS, [
    BarcodeFormat.QR_CODE,
    BarcodeFormat.EAN_13,
    BarcodeFormat.EAN_8,
    BarcodeFormat.UPC_A,
    BarcodeFormat.UPC_E,
    BarcodeFormat.CODE_128,
    BarcodeFormat.CODE_39,
    BarcodeFormat.CODE_93,
    BarcodeFormat.ITF,
  ]],
])
const reader = new BrowserMultiFormatReader(hints)

function stopCamera() {
  controls?.stop()
  controls = null
  scanning.value = false
}

function close() {
  stopCamera()
  emit('close')
}

function finish(value: string) {
  stopCamera()
  emit('scan', value)
}

async function startCamera() {
  stopCamera()
  error.value = ''
  if (!navigator.mediaDevices?.getUserMedia) {
    error.value = '当前环境无法调用摄像头（需 HTTPS）'
    return
  }
  await nextTick()
  const video = videoRef.value
  if (!video) return
  scanning.value = true
  try {
    controls = await reader.decodeFromConstraints(
      { video: { facingMode: { ideal: 'environment' } } },
      video,
      (result) => {
        if (result) finish(result.getText())
      },
    )
  } catch (err) {
    scanning.value = false
    const name = (err as { name?: string })?.name || ''
    if (name === 'NotAllowedError' || name === 'PermissionDeniedError') {
      error.value = '未获得相机权限，请在浏览器设置中允许'
    } else if (name === 'NotFoundError' || name === 'DevicesNotFoundError') {
      error.value = '未检测到可用摄像头'
    } else {
      error.value = '摄像头启动失败，请改用相册识别'
    }
  }
}

async function onPickImage(e: Event) {
  const input = e.target as HTMLInputElement
  const file = input.files?.[0]
  input.value = ''
  if (!file) return
  error.value = ''
  const url = URL.createObjectURL(file)
  try {
    const result = await reader.decodeFromImageUrl(url)
    finish(result.getText())
  } catch {
    error.value = '未能从图片中识别出条码或二维码'
  } finally {
    URL.revokeObjectURL(url)
  }
}

watch(() => props.open, (isOpen) => {
  if (isOpen) startCamera()
  else stopCamera()
})

onBeforeUnmount(stopCamera)
</script>
