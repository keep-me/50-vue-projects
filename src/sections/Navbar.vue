<template>
    <header 
        class="fixed top-0 right-0 left-0 z-50 transition-colors duration-300"
        :class="isDark ? 'bg-gray-900/95' : 'bg-black/90'">
        <div class="mx-auto max-w-7xl">
            <div class="c-space flex items-center justify-between py-5">
                <div class="flex items-center justify-center gap-2">
                    <img class="h-20 w-20" src="@/assets/logo.png" alt="" />
                </div>
                <div class="flex items-center justify-center gap-8">
                    <div
                        v-for="item in navList"
                        :key="item.id"
                        @click="currentTab = item.id"
                        :class="[
                            'font-mono transition-all hover:scale-105 cursor-pointer',
                            isDark ? 'text-gray-300' : 'text-gray-200',
                            currentTab === item.id 
                                ? 'border-b-2 border-blue-400' 
                                : 'border-b-0',
                        ]">
                        <a :href="item.link">{{ item.title }}</a>
                    </div>
                    
                    <!-- 暗黑模式切换按钮 -->
                    <button
                        @click="toggleDarkMode"
                        class="relative w-14 h-7 rounded-full transition-colors duration-300 focus:outline-none focus:ring-2 focus:ring-blue-500"
                        :class="isDark ? 'bg-blue-600' : 'bg-gray-300'">
                        <span
                            class="absolute top-1 w-5 h-5 rounded-full transition-all duration-300 flex items-center justify-center"
                            :class="isDark ? 'left-8 bg-white' : 'left-1 bg-white'">
                            <i 
                                :class="isDark ? 'fas fa-moon text-blue-600 text-xs' : 'fas fa-sun text-yellow-500 text-xs'">
                            </i>
                        </span>
                    </button>
                </div>
            </div>
        </div>
    </header>
</template>

<script setup>
    import { ref, onMounted, onUnmounted } from 'vue'
    import { navList } from '../constants/index'

    const currentTab = ref(1)
    
    // 暗黑模式状态
    const isDark = ref(false)
    let mediaQuery = null

    // 启用暗黑模式
    const enableDarkMode = () => {
        isDark.value = true
        document.documentElement.classList.add('dark')
        localStorage.setItem('theme', 'dark')
    }

    // 禁用暗黑模式
    const disableDarkMode = () => {
        isDark.value = false
        document.documentElement.classList.remove('dark')
        localStorage.setItem('theme', 'light')
    }

    // 切换暗黑模式
    const toggleDarkMode = () => {
        if (isDark.value) {
            disableDarkMode()
        } else {
            enableDarkMode()
        }
    }

    // 处理系统主题变化
    const handleSystemThemeChange = (e) => {
        const savedTheme = localStorage.getItem('theme')
        if (!savedTheme) {
            if (e.matches) {
                enableDarkMode()
            } else {
                disableDarkMode()
            }
        }
    }

    // 组件挂载时初始化
    onMounted(() => {
        // 从 localStorage 恢复暗黑模式偏好
        const savedTheme = localStorage.getItem('theme')
        const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches
        
        if (savedTheme === 'dark' || (!savedTheme && prefersDark)) {
            enableDarkMode()
        } else {
            disableDarkMode()
        }

        // 监听系统主题变化
        mediaQuery = window.matchMedia('(prefers-color-scheme: dark)')
        mediaQuery.addEventListener('change', handleSystemThemeChange)
    })

    // 组件卸载时清理
    onUnmounted(() => {
        if (mediaQuery) {
            mediaQuery.removeEventListener('change', handleSystemThemeChange)
        }
    })
</script>
