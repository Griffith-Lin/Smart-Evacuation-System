<template>
  <el-config-provider :locale="locale">
    <router-view />
  </el-config-provider>
</template>

<script setup>
import { computed, watch } from 'vue'
import { useRoute } from 'vue-router'
import zhCn from 'element-plus/es/locale/lang/zh-cn'
import en from 'element-plus/es/locale/lang/en'
import { useI18n } from './locales'

const route = useRoute()
const { language, t } = useI18n()
const locale = computed(() => language.value === 'en-US' ? en : zhCn)
watch([language, () => route.meta?.title], ([value, title]) => {
  document.documentElement.lang = value === 'en-US' ? 'en' : 'zh-CN'
  const pageTitle = typeof title === 'string' ? t(title) : ''
  document.title = pageTitle ? `${pageTitle} | AIoT Platform` : 'AIoT Platform'
}, { immediate: true })
</script>
