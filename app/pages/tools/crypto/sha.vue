<template>
  <section class="bg-white rounded-2xl border border-slate-100 shadow-sm p-6">

    <div class="flex flex-col lg:flex-row gap-4 items-stretch">
      <!-- 输入 -->
      <div class="flex-1 min-w-0 bg-white rounded-xl p-4 border border-slate-200 flex flex-col gap-3">
        <div class="flex items-center justify-between">
          <span class="text-xs font-medium text-slate-500">{{ $t('ui.crypto.sha.inputLabel') }}</span>
          <button @click="input = $t('ui.crypto.sha.example')" class="text-xs text-indigo-500 hover:text-indigo-600 hover:underline">📝 {{ $t('common.example') }}</button>
        </div>
        <div>
          <label class="block text-xs text-slate-500 mb-1">{{ $t('ui.crypto.sha.algorithmLabel') }}</label>
          <select v-model="algo" class="w-full h-10 px-3 text-sm rounded-lg border border-slate-200 bg-white">
            <option value="SHA-1">SHA-1 (160-bit)</option>
            <option value="SHA-256">SHA-256 (256-bit)</option>
            <option value="SHA-384">SHA-384 (384-bit)</option>
            <option value="SHA-512">SHA-512 (512-bit)</option>
          </select>
          <div v-if="algo === 'SHA-1'" class="mt-2 p-2 rounded-lg bg-amber-50 border border-amber-100 text-xs text-amber-700 flex items-start gap-1.5">
            <component :is="icons.AlertCircle" class="w-3.5 h-3.5 shrink-0 mt-0.5" />
            <span>{{ $t('ui.crypto.sha.sha1Warning') }}</span>
          </div>
        </div>
        <textarea
          v-model="input"
          :placeholder="$t('ui.crypto.sha.inputPlaceholder')"
          class="w-full h-[260px] p-3 text-sm rounded-lg border border-slate-200 font-mono resize-none focus:outline-none focus:ring-2 focus:ring-indigo-500/20 focus:border-indigo-400"
        />
      </div>

      <!-- 操作按钮 -->
      <div class="flex lg:flex-col items-center justify-center gap-2 shrink-0">
        <CopyButton :text="hexLower" :label="$t('common.copy')" />
        <button
          @click="input = ''"
          class="h-8 px-3 rounded-lg text-xs text-slate-400 hover:text-slate-600 hover:bg-slate-100 transition"
        >{{ $t('common.clear') }}</button>
      </div>

      <!-- 输出 -->
      <div class="flex-1 min-w-0 bg-white rounded-xl p-4 border border-slate-200 flex flex-col">
        <div class="flex items-center justify-between mb-2">
          <span class="text-xs font-medium text-slate-500">{{ $t('ui.crypto.sha.resultLabel') }}</span>
          <span v-if="hexLower" class="text-xs text-slate-400 font-mono">{{ algo }}</span>
        </div>
        <template v-if="hexLower">
          <div class="space-y-3">
            <div>
              <div class="flex items-center justify-between mb-1">
                <span class="text-xs text-slate-500">{{ $t('ui.crypto.sha.hexLower') }}</span>
                <CopyButton :text="hexLower" :label="$t('common.copy')" />
              </div>
              <div class="p-3 bg-slate-50 rounded-lg font-mono text-sm text-slate-700 break-all">{{ hexLower }}</div>
            </div>
            <div>
              <div class="flex items-center justify-between mb-1">
                <span class="text-xs text-slate-500">{{ $t('ui.crypto.sha.hexUpper') }}</span>
                <CopyButton :text="hexUpper" :label="$t('common.copy')" />
              </div>
              <div class="p-3 bg-slate-50 rounded-lg font-mono text-sm text-slate-700 break-all">{{ hexUpper }}</div>
            </div>
            <div>
              <div class="flex items-center justify-between mb-1">
                <span class="text-xs text-slate-500">Base64</span>
                <CopyButton :text="b64" :label="$t('common.copy')" />
              </div>
              <div class="p-3 bg-slate-50 rounded-lg font-mono text-sm text-slate-700 break-all">{{ b64 }}</div>
            </div>
          </div>
        </template>
        <div v-else-if="errMsg" class="p-3 bg-red-50 rounded-lg text-sm text-red-600 border border-red-100 flex items-center gap-2">
          <component :is="icons.AlertCircle" class="w-4 h-4 shrink-0" />
          {{ errMsg }}
        </div>
        <div
          v-else
          class="w-full flex-1 min-h-[200px] flex flex-col items-center justify-center gap-2 text-xs text-slate-400"
        >
          <component :is="icons.Hash" class="w-8 h-8 text-slate-300" />
          <span>{{ $t('ui.crypto.sha.emptyHint') }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import * as icons from 'lucide-vue-next'

const { t } = useI18n()

type ShaAlgo = 'SHA-1' | 'SHA-256' | 'SHA-384' | 'SHA-512'

const algo = ref<ShaAlgo>('SHA-256')
const input = ref('')
const hexLower = ref('')
const hexUpper = ref('')
const b64 = ref('')
const errMsg = ref('')

let seq = 0
let timer: ReturnType<typeof setTimeout> | null = null

function bytesToHex(bytes: Uint8Array): string {
  return Array.from(bytes).map(b => b.toString(16).padStart(2, '0')).join('')
}

function bytesToBase64(bytes: Uint8Array): string {
  let s = ''
  for (let i = 0; i < bytes.length; i++) s += String.fromCharCode(bytes[i]!)
  return btoa(s)
}

async function compute() {
  const mySeq = ++seq
  errMsg.value = ''
  if (!input.value) {
    hexLower.value = ''
    hexUpper.value = ''
    b64.value = ''
    return
  }
  if (!globalThis.crypto?.subtle) {
    errMsg.value = t('ui.crypto.sha.errWebCrypto')
    return
  }
  try {
    const data = new TextEncoder().encode(input.value)
    const digest = await crypto.subtle.digest(algo.value, data)
    if (mySeq !== seq) return
    const bytes = new Uint8Array(digest)
    hexLower.value = bytesToHex(bytes)
    hexUpper.value = hexLower.value.toUpperCase()
    b64.value = bytesToBase64(bytes)
  } catch (e: any) {
    if (mySeq !== seq) return
    errMsg.value = t('ui.crypto.sha.errCompute') + ': ' + (e?.message || e)
  }
}

watch([input, algo], ([val]) => {
  if (timer) clearTimeout(timer)
  if (!val) {
    seq++
    hexLower.value = ''
    hexUpper.value = ''
    b64.value = ''
    errMsg.value = ''
    return
  }
  timer = setTimeout(compute, 120)
})

onBeforeUnmount(() => {
  if (timer) clearTimeout(timer)
})
</script>
