<script lang="ts" setup>
import { computed, ref, onMounted } from 'vue'
import { nodeViewProps, NodeViewWrapper } from '@tiptap/vue-3'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { getExampleUrl, getServiceSrc } from './embed'
const props = defineProps({
  ...nodeViewProps,
})
const originalLink = ref<string>('')

const src = computed({
  get: () => props.node.attrs.src,
  set: (value: string) => {
    originalLink.value = value
    props.updateAttributes({ src: value })
  },
})
const resolvedService = computed(() => props.node.attrs.service || 'iframe')

function handleConfirm() {
  const result = getServiceSrc(resolvedService.value, originalLink.value.trim())
  // 校验链接合法
  if (result.validLink && result.validId) {
    src.value = result.src
  }
}
function handleExmaple() {
  const url = getExampleUrl(resolvedService.value)
  if (url) {
    const result = getServiceSrc(resolvedService.value, url)
    src.value = result.src
  }
}
onMounted(() => {
  originalLink.value = props.node.attrs.src
})
</script>

<template>
  <NodeViewWrapper as="section">
    <div class="flex flex-row relative items-center" v-if="!src">
      <Input v-model:model-value="originalLink" type="url" class="h-12 pr-40" autofocus placeholder="输入链接"> </Input>
      <div class="flex gap-2 absolute right-1 w-36">
        <Button type="button" @click="handleExmaple" variant="outline">示例</Button>
        <Button type="button" @click="handleConfirm">确认</Button>
      </div>
    </div>
    <iframe v-if="src" :src="src" frameborder="0" allowfullscreen="true"></iframe>
  </NodeViewWrapper>
</template>
