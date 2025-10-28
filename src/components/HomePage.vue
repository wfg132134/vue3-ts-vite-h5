<template>
  <div>
    <header-common></header-common>
    <!-- Tailwind CSS 测试 -->
    <div class="flex items-center justify-center p-8 bg-gradient-to-r from-blue-500 to-purple-600">
      <div class="bg-white rounded-lg shadow-xl p-6 max-w-md">
        <h1 class="text-3xl font-bold text-gray-800 mb-4">Tailwind CSS 已成功配置！</h1>
        <p class="text-gray-600">如果你能看到这个漂亮的样式，说明 Tailwind CSS 正在正常工作。</p>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import HeaderCommon from "@/components/layout/HeaderCommon.vue";

</script>

<style lang="scss" scoped>

</style>
