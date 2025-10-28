<template>
  <div>
    <header-common></header-common>
    <!-- Tailwind CSS 测试 -->
    <div class="p-8 bg-blue-100 rounded-lg shadow-md max-w-md mx-auto mt-8">
      <h2 class="text-2xl font-bold text-blue-800 mb-4">Tailwind CSS 测试</h2>
      <p class="text-gray-700 mb-4">如果你能看到这个蓝色背景的卡片样式，说明 Tailwind CSS 已经成功配置！</p>
      <button class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded transition-colors">
        测试按钮
      </button>
    </div>
  </div>
</template>

<script lang="ts" setup>
import HeaderCommon from "@/components/layout/HeaderCommon.vue";

</script>

<style lang="scss" scoped>

</style>
