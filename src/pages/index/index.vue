<template>
  <view class="p-30rpx bg-gray-50 min-h-100vh">
    
    <view class="mb-40rpx">
      <text class="text-32rpx font-bold mb-20rpx block">1. 布局布局 (Flex)</text>
      <view class="flex items-center justify-between p-20rpx bg-white rounded-16rpx shadow-sm">
        <view class="w-100rpx h-100rpx bg-blue-400 rounded-12rpx"></view>
        <view class="w-100rpx h-100rpx bg-blue-500 rounded-12rpx"></view>
        <view class="w-100rpx h-100rpx bg-blue-600 rounded-12rpx"></view>
      </view>
    </view>

    <view class="mb-40rpx">
      <text class="text-32rpx font-bold mb-20rpx block">2. 文字样式 (Typography)</text>
      <view class="bg-white p-20rpx rounded-16rpx">
        <view class="text-40rpx font-bold text-red-500">大标题 (text-40rpx)</view>
        <view class="text-28rpx text-gray-500 italic">副标题，灰色斜体</view>
        <view class="text-32rpx color-#007aff underline mt-10rpx">自定义颜色与下划线</view>
      </view>
    </view>

    <view class="mb-40rpx">
      <text class="text-32rpx font-bold mb-20rpx block">3. 装饰与边框 (Decoration)</text>
      <view class="flex flex-wrap gap-20rpx">
        <view class="p-20rpx border-2rpx border-solid border-green-500 rounded-20rpx">实线边框</view>
        <view class="p-20rpx border-dashed border-2rpx border-orange-500 rounded-20rpx">虚线边框</view>
        <view class="p-20rpx shadow-lg bg-white rounded-full">阴影效果</view>
      </view>
    </view>

    <view class="mb-40rpx">
      <text class="text-32rpx font-bold mb-20rpx block">4. 任意值 (Arbitrary)</text>
      <view class="h-100rpx w-full bg-[rgb(255,100,20)] rounded-10rpx text-center leading-100rpx text-white">
        使用 [] 设置任意颜色
      </view>
    </view>

    <view class="mb-40rpx">
      <text class="text-32rpx font-bold mb-20rpx block">5. 点击态 (Active)</text>
      <button class="bg-blue-500 text-white active:bg-blue-700 active:scale-95 transition-all">
        按下我会有反馈
      </button>
    </view>

  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
const title = ref('Hello')
</script>