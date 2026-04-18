<template>
    <section class="c-space" id="Projects">
        <!-- 搜索和筛选区域 -->
        <div class="mb-8 space-y-6">
            <!-- 搜索框 -->
            <div class="relative max-w-md mx-auto">
                <input
                    v-model="searchQuery"
                    type="text"
                    placeholder="搜索项目..."
                    class="w-full px-4 py-3 pl-12 rounded-lg border border-gray-300 dark:border-gray-600 bg-white dark:bg-gray-800 text-gray-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all"
                />
                <i class="fas fa-search absolute left-4 top-1/2 transform -translate-y-1/2 text-gray-400"></i>
            </div>

            <!-- 分类筛选 -->
            <div class="flex flex-wrap justify-center gap-3">
                <button
                    v-for="category in categories"
                    :key="category.id"
                    @click="selectedCategory = category.id"
                    :class="[
                        'px-4 py-2 rounded-full text-sm font-medium transition-all duration-200 flex items-center gap-2',
                        selectedCategory === category.id
                            ? 'bg-blue-500 text-white shadow-md'
                            : 'bg-gray-100 dark:bg-gray-700 text-gray-700 dark:text-gray-300 hover:bg-gray-200 dark:hover:bg-gray-600'
                    ]">
                    <i :class="`fas ${category.icon}`"></i>
                    <span>{{ category.name }}</span>
                    <span
                        v-if="category.id !== 'all'"
                        class="px-2 py-0.5 text-xs rounded-full bg-white/20">
                        {{ getCategoryCount(category.id) }}
                    </span>
                </button>
            </div>

            <!-- 搜索结果统计 -->
            <div class="text-center text-gray-500 dark:text-gray-400 text-sm">
                找到 <span class="font-semibold text-blue-500">{{ filteredProjects.length }}</span> 个项目
            </div>
        </div>

        <!-- 项目列表 -->
        <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-5">
            <div
                v-for="item in paginatedProjects"
                :key="item.id"
                class="relative overflow-hidden rounded-lg group">
                <div class="aspect-video">
                    <img 
                        :src="item.image" 
                        :alt="item.title" 
                        class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-110"
                    />
                </div>

                <div
                    class="absolute inset-0 flex flex-col items-center justify-center bg-black/70 font-mono opacity-0 transition-opacity duration-300 ease-in-out group-hover:opacity-100">
                    <h3 class="mb-2 text-lg font-bold text-white text-center px-2">{{ item.title }}</h3>
                    <span class="mb-4 text-xs text-gray-300 uppercase tracking-wider">
                        {{ getCategoryName(item.category) }}
                    </span>
                    <RouterLink
                        :to="item.link"
                        class="rounded-md bg-blue-500 px-4 py-2 text-white transition-colors duration-200 hover:bg-blue-600">
                        Live Demo
                    </RouterLink>
                </div>
            </div>
        </div>

        <!-- 无结果提示 -->
        <div
            v-if="filteredProjects.length === 0"
            class="text-center py-16">
            <i class="fas fa-search text-6xl text-gray-300 dark:text-gray-600 mb-4"></i>
            <h3 class="text-xl font-semibold text-gray-600 dark:text-gray-400 mb-2">未找到匹配的项目</h3>
            <p class="text-gray-500 dark:text-gray-500">请尝试其他关键词或分类</p>
        </div>

        <!-- 分页控件 -->
        <div
            v-if="totalPages > 1"
            class="flex justify-center items-center gap-2 mt-8">
            <button
                @click="currentPage = Math.max(1, currentPage - 1)"
                :disabled="currentPage === 1"
                class="px-3 py-2 rounded-lg bg-gray-100 dark:bg-gray-700 text-gray-700 dark:text-gray-300 disabled:opacity-50 disabled:cursor-not-allowed hover:bg-gray-200 dark:hover:bg-gray-600 transition-colors">
                <i class="fas fa-chevron-left"></i>
            </button>

            <button
                v-for="page in visiblePages"
                :key="page"
                @click="currentPage = page"
                :class="[
                    'px-4 py-2 rounded-lg transition-colors',
                    currentPage === page
                        ? 'bg-blue-500 text-white'
                        : 'bg-gray-100 dark:bg-gray-700 text-gray-700 dark:text-gray-300 hover:bg-gray-200 dark:hover:bg-gray-600'
                ]">
                {{ page }}
            </button>

            <button
                @click="currentPage = Math.min(totalPages, currentPage + 1)"
                :disabled="currentPage === totalPages"
                class="px-3 py-2 rounded-lg bg-gray-100 dark:bg-gray-700 text-gray-700 dark:text-gray-300 disabled:opacity-50 disabled:cursor-not-allowed hover:bg-gray-200 dark:hover:bg-gray-600 transition-colors">
                <i class="fas fa-chevron-right"></i>
            </button>
        </div>
    </section>
</template>

<script setup>
    import { ref, computed } from 'vue'
    import { projectList, categories } from '../constants'

    // 搜索和筛选状态
    const searchQuery = ref('')
    const selectedCategory = ref('all')
    const currentPage = ref(1)
    const itemsPerPage = ref(15)

    // 过滤后的项目列表
    const filteredProjects = computed(() => {
        let result = projectList

        // 分类筛选
        if (selectedCategory.value !== 'all') {
            result = result.filter(item => item.category === selectedCategory.value)
        }

        // 搜索筛选
        if (searchQuery.value.trim()) {
            const query = searchQuery.value.toLowerCase().trim()
            result = result.filter(item => 
                item.title.toLowerCase().includes(query) ||
                item.link.toLowerCase().includes(query)
            )
        }

        return result
    })

    // 分页后的项目列表
    const paginatedProjects = computed(() => {
        const start = (currentPage.value - 1) * itemsPerPage.value
        const end = start + itemsPerPage.value
        return filteredProjects.value.slice(start, end)
    })

    // 总页数
    const totalPages = computed(() => {
        return Math.ceil(filteredProjects.value.length / itemsPerPage.value)
    })

    // 可见的页码（最多显示5个）
    const visiblePages = computed(() => {
        const total = totalPages.value
        if (total <= 5) {
            return Array.from({ length: total }, (_, i) => i + 1)
        }

        const current = currentPage.value
        let start = Math.max(1, current - 2)
        let end = Math.min(total, start + 4)

        if (end - start < 4) {
            start = Math.max(1, end - 4)
        }

        return Array.from({ length: end - start + 1 }, (_, i) => start + i)
    })

    // 获取分类数量
    const getCategoryCount = (categoryId) => {
        return projectList.filter(item => item.category === categoryId).length
    }

    // 获取分类名称
    const getCategoryName = (categoryId) => {
        const category = categories.find(cat => cat.id === categoryId)
        return category ? category.name : categoryId
    }

    // 当搜索或分类变化时，重置到第一页
    const resetPage = () => {
        currentPage.value = 1
    }

    // 监听搜索和分类变化
    const unwatchSearchQuery = () => {
        // 这里可以使用 watch 来监听变化，不过在 setup 中我们可以直接在模板中使用 computed
    }
</script>

<style scoped></style>
