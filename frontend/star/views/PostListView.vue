<script setup>
/**
 * 影云CMS 2.0 | 基于 PHP + Node.js 的轻量内容管理系统
 * Copyright © 2026 影云网络科技（石家庄）有限公司
 * 开源协议：AGPLv3 License
 * GitHub：https://github.com/sjzyingyunkeji/yinyun-cms
 * 本程序遵循 AGPLv3 协议：公网提供服务、衍生分发时，必须同步开放对应源码；
 * 如有商用授权、定制合作需求，欢迎联系：info@sjzyingyun.cn
 */


import { onMounted, computed, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { postApi, categoryApi, tagApi } from '../../core/api/index.js'
import { useSiteStore } from '../../core/stores/site.js'
import { applySeo, absoluteUrl } from '../../core/utils/seo.js'
import Pagination from '../../shared/components/Pagination.vue'
import EmptyState from '../../shared/components/EmptyState.vue'
import LoadingSpinner from '../../shared/components/LoadingSpinner.vue'
import { postLocation } from '../../core/utils/postLink.js'

const route = useRoute()
const router = useRouter()
const site = useSiteStore()

const posts = ref([])
const categories = ref([])
const tags = ref([])
const loading = ref(true)
const page = ref(1)
const pages = ref(1)
const total = ref(0)

// 排序方式：latest 按发布时间 / hot 按热度
const sort = ref('latest')
const sortOptions = [
  { value: 'latest', label: '最新发布' },
  { value: 'hot', label: '热门阅读' },
]

const isCategory = () => route.name === 'category-posts'
const isTag = () => route.name === 'tag-posts'

// 当前分类 / 标签（按路由里的 slug 匹配，地址沿用主流博客的别名形式）
const currentCategory = computed(() => categories.value.find((c) => c.slug === route.params.slug) || null)
const currentTag = computed(() => tags.value.find((t) => t.slug === route.params.slug) || null)

const title = ref('全部文章')

async function loadPosts(p = 1) {
  loading.value = true
  try {
    // 接口按数字 id 过滤，这里用已加载的分类/标签列表把 slug 换成 id
    const params = { page: p, size: 10, sort: sort.value }
    if (isCategory() && currentCategory.value) {
      params.category_id = currentCategory.value.id
    } else if (isTag() && currentTag.value) {
      params.tag_id = currentTag.value.id
    }
    const data = await postApi.list(params)
    posts.value = data.items || []
    page.value = data.page || p
    pages.value = data.pages || 1
    total.value = data.total || 0

    if (isCategory()) {
      title.value = currentCategory.value ? `分类 · ${currentCategory.value.name}` : '分类文章'
    } else if (isTag()) {
      title.value = currentTag.value ? `标签 · ${currentTag.value.name}` : '标签文章'
    } else {
      title.value = '全部文章'
    }

    // 标题与静态页里服务端渲染的一致：`<页面名> · <站点名>`
    applySeo({
      title: `${title.value} · ${site.settings.site_name || '影云CMS'}`,
      url: absoluteUrl(route.path),
    })
  } finally {
    loading.value = false
  }
}

function formatDate(dateStr) {
  if (!dateStr) return ''
  return dateStr.slice(0, 10)
}

function onPageChange(p) {
  loadPosts(p)
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function setSort(value) {
  if (sort.value === value) return
  sort.value = value
  loadPosts(1)
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function goCategory(category) {
  if (category?.slug) {
    router.push({ name: 'category-posts', params: { slug: category.slug } })
  } else {
    router.push({ name: 'posts' })
  }
}

onMounted(async () => {
  // 分类/标签名用于页面标题，先取回再加载文章列表，避免标题先显示兜底文案
  try {
    const [cats, tagList] = await Promise.all([categoryApi.list(), tagApi.list()])
    categories.value = Array.isArray(cats) ? cats : []
    tags.value = Array.isArray(tagList) ? tagList : []
  } finally { /* ignore */ }
  await loadPosts(1)
})

// 同一组件复用于「文章 / 分类 / 标签」三种路由：路由名变化也必须重新加载，
// 否则 /tag/php → /category/tech 这类跨类型切换会停留在旧数据与旧标题上
watch(
  () => [route.name, route.params.slug],
  () => loadPosts(1)
)
</script>

<template>
  <div class="page-enter relative pt-28 pb-10">
    <div class="max-w-6xl mx-auto px-5">
      <header class="mb-10 animate-fade-up">
        <div class="text-[11px] tracking-[0.3em] text-star-dim mb-3">ARTICLES</div>
        <h1 class="font-serif text-3xl md:text-4xl font-bold text-white mb-3">{{ title }}</h1>
        <p class="text-sm text-slate-400">
          共 <span class="text-star-glow" v-count-up="total">{{ total }}</span> 篇文章，按{{ sort === 'hot' ? '热度' : '时间' }}排列
        </p>
      </header>

      <!-- 筛选 -->
      <div v-stagger class="flex flex-wrap items-center gap-2 mb-8">
        <button
          v-for="opt in sortOptions"
          :key="opt.value"
          class="chip"
          :class="sort === opt.value ? 'chip-active' : ''"
          @click="setSort(opt.value)"
        >
          {{ opt.label }}
        </button>

        <span class="w-px h-4 bg-white/10 mx-1" />

        <button class="chip" :class="!isCategory() && !isTag() ? 'chip-active' : ''" @click="goCategory(null)">全部</button>
        <button
          v-for="cat in categories"
          :key="cat.id"
          class="chip"
          :class="isCategory() && route.params.slug === cat.slug ? 'chip-active' : ''"
          @click="goCategory(cat)"
        >
          {{ cat.name }}
        </button>
      </div>

      <LoadingSpinner v-if="loading" text="正在加载文章…" />

      <div v-else-if="posts.length" v-stagger class="space-y-4">
        <router-link
          v-for="post in posts"
          :key="post.id"
          :to="postLocation(post)"
          class="block group"
        >
          <article class="glass p-6 md:p-7 hover-lift star-glow-card">
            <div class="flex items-center gap-2.5 mb-3">
              <span class="tag-category">{{ post.category_name || '未分类' }}</span>
              <span v-if="post.is_top" class="tag-pinned">置顶</span>
              <span class="text-meta">{{ formatDate(post.published_at || post.created_at) }}</span>
              <span class="text-meta flex items-center gap-1 ml-auto">
                <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z" />
                  <circle cx="12" cy="12" r="3" />
                </svg>
                <span v-count-up="post.views">{{ post.views }}</span>
              </span>
            </div>

            <h2 class="font-serif text-xl md:text-2xl font-bold text-slate-100 group-hover:text-star-glow transition-colors duration-300 mb-2.5 leading-snug">
              {{ post.title }}
            </h2>

            <p class="text-sm text-slate-400 leading-relaxed line-clamp-2">{{ post.summary || '暂无摘要。' }}</p>

            <div v-if="post.tags && post.tags.length" class="mt-4 flex flex-wrap items-center gap-2">
              <span v-for="tag in post.tags" :key="tag.id || tag.name" class="tag-post">{{ tag.name }}</span>
            </div>
          </article>
        </router-link>
      </div>

      <div v-else class="glass p-4">
        <EmptyState icon="file" text="该分类下还没有文章" />
      </div>

      <div v-if="pages > 1" class="mt-12 flex justify-center">
        <Pagination :page="page" :pages="pages" :total="total" @change="onPageChange" />
      </div>
    </div>
  </div>
</template>
