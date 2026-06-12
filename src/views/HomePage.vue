<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-50 via-pink-50/30 to-slate-50 relative">
    <canvas ref="particleCanvas" class="fixed inset-0 pointer-events-none z-0"></canvas>
    <div v-if="drawerOpen" class="fixed inset-0 bg-black/50 z-40 sm:hidden" @click="closeDrawer"></div>
    
    <header class="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-slate-100">
      <div class="w-full sm:w-[90%] sm:mx-auto px-4 sm:px-6">
        <div class="flex items-center justify-between h-16">
          <div class="flex items-center sm:flex-1 w-20 sm:w-auto">
            <button @click="openDrawer" class="sm:hidden p-2 -ml-2 rounded-lg hover:bg-slate-100 transition-colors">
              <svg class="w-6 h-6 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
              </svg>
            </button>
          </div>

          <div class="flex items-center justify-center flex-1 sm:flex-none">
            <div v-if="settings.logo" class="w-9 h-9 rounded-lg overflow-hidden bg-slate-100 flex-shrink-0 sm:hidden">
              <img :src="getImageUrl(settings.logo)" :alt="settings.siteName || 'Logo'" class="w-full h-full object-contain" />
            </div>
            <div v-else class="w-9 h-9 bg-gradient-to-br from-indigo-900 to-indigo-700 rounded-lg flex items-center justify-center flex-shrink-0 sm:hidden">
              <span class="text-white text-sm font-bold">T</span>
            </div>
          </div>

          <div class="flex items-center justify-end gap-2 sm:gap-4 w-20 sm:w-auto">
            <button
              @click="toggleTheme"
              class="w-9 h-9 flex items-center justify-center rounded-xl transition-all duration-300"
              :class="isDark ? 'bg-primary/10 text-primary hover:bg-primary/20' : 'bg-slate-100 text-slate-500 hover:bg-slate-200'"
              :title="isDark ? '切换到亮色模式' : '切换到暗色模式'"
            >
              <svg v-if="isDark" class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 3a1 1 0 011 1v1a1 1 0 11-2 0V4a1 1 0 011-1zM12 19a1 1 0 011 1v1a1 1 0 11-2 0v-1a1 1 0 011-1zM21 12a1 1 0 01-1 1h-1a1 1 0 110-2h1a1 1 0 011 1zM5 12a1 1 0 01-1 1H3a1 1 0 110-2h1a1 1 0 011 1zM18.36 5.64a1 1 0 010 1.41l-.7.7a1 1 0 11-1.42-1.42l.7-.7a1 1 0 011.42 0zM7.76 16.24a1 1 0 010 1.42l-.7.7a1 1 0 01-1.42-1.42l.7-.7a1 1 0 011.42 0z" />
              </svg>
              <svg v-else class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M21.752 15.002A9.718 9.718 0 0118 15.75c-5.385 0-9.75-4.365-9.75-9.75 0-1.33.266-2.597.748-3.752A9.753 9.753 0 003 11.25C3 16.635 7.365 21 12.75 21a9.753 9.753 0 009.002-5.998z" />
              </svg>
            </button>
          </div>
        </div>
      </div>
    </header>

    <aside 
      class="fixed left-0 top-0 h-full w-64 bg-white border-r border-slate-200 z-50 transform transition-transform duration-300 ease-in-out sm:translate-x-0"
      :class="drawerOpen ? 'translate-x-0' : '-translate-x-full'"
    >
      <div class="p-4 border-b border-slate-100 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div v-if="settings.logo" class="w-7 h-7 rounded overflow-hidden bg-slate-100 flex-shrink-0">
            <img :src="getImageUrl(settings.logo)" :alt="settings.siteName || 'Logo'" class="w-full h-full object-contain" />
          </div>
          <div v-else class="w-7 h-7 bg-gradient-to-br from-indigo-900 to-indigo-700 rounded flex items-center justify-center flex-shrink-0">
            <span class="text-white text-xs font-bold">T</span>
          </div>
          <span class="font-semibold text-slate-800 text-sm">{{ settings.siteName || 'TabHub' }}</span>
        </div>
        <button @click="closeDrawer" class="sm:hidden p-2 -mr-2 rounded-lg hover:bg-slate-100 transition-colors">
          <svg class="w-5 h-5 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <nav class="p-4 space-y-1">
        <button
          @click="scrollToCategory(null); closeDrawer()"
          :class="['category-nav-btn', { active: !activeTab && !activeCategoryId }]"
        >
          全部网站
          <span class="nav-count">{{ sites.length }}</span>
        </button>
        <button
          v-for="category in topCategories"
          :key="category.id"
          @click="scrollToCategory(category); closeDrawer()"
          :class="['category-nav-btn', { active: activeCategoryId === category.id }]"
        >
          {{ category.name }}
          <span class="nav-count">{{ getCategorySiteCount(category) }}</span>
        </button>
      </nav>
    </aside>

    <main class="w-full px-4 sm:px-6 py-6 sm:pl-[280px]">
      <div class="w-full sm:w-[90%] sm:mx-auto">
        <div v-if="loading" class="space-y-6">
          <div class="skeleton-banner">
            <div class="skeleton-banner-image"></div>
            <div class="skeleton-search-wrapper">
              <div class="skeleton-search-box"></div>
            </div>
          </div>
          
          <div v-for="i in 3" :key="i" class="skeleton-section">
            <div class="skeleton-title"></div>
            <div class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 2xl:grid-cols-6 gap-4">
              <div v-for="j in 6" :key="j" class="skeleton-card">
                <div class="skeleton-icon"></div>
                <div class="skeleton-text skeleton-text-sm"></div>
                <div class="skeleton-text skeleton-text-xs"></div>
              </div>
            </div>
          </div>
        </div>

        <div v-else>
        <div class="relative mb-6">
          <img 
            v-if="settings.bannerImage"
            :src="getImageUrl(settings.bannerImage)" 
            alt="banner"
            class="w-full h-[200px] sm:h-[300px] md:h-[400px] lg:h-[500px] object-cover rounded-xl"
          />
          <div v-else class="w-full h-[200px] sm:h-[300px] md:h-[400px] lg:h-[500px] bg-gradient-to-br from-slate-200 to-slate-300 rounded-xl flex flex-col items-center justify-center gap-3">
            <span class="text-slate-400 text-base">暂无 Banner</span>
          </div>
          <div class="absolute inset-0 flex flex-col items-center justify-center bg-gradient-to-b from-black/40 via-black/20 to-transparent rounded-xl">
            <div class="flex items-center gap-3 mb-4 sm:mb-6">
              <div v-if="settings.siteName" class="text-white text-lg sm:text-xl md:text-2xl drop-shadow-lg text-center">{{ settings.siteName }}</div>
            </div>
            <div class="w-full px-4 sm:px-0 relative" ref="searchContainer">
              <div class="relative w-full sm:w-[95%] max-w-2xl mx-auto">
                <div class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 flex items-center gap-1 z-10">
                  <button
                    @click.stop="showEngineMenu = !showEngineMenu"
                    class="flex items-center gap-1 sm:gap-1.5 pl-1.5 sm:pl-2 pr-1.5 sm:pr-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 transition-all duration-200 text-white/80 hover:text-white border border-white/10 hover:border-white/20"
                    title="切换搜索引擎"
                  >
                    <img v-if="currentEngine.icon" :src="currentEngine.icon" class="w-4 h-4 flex-shrink-0" />
                    <span class="text-xs font-medium hidden sm:inline">{{ currentEngine.name }}</span>
                    <svg class="w-3 h-3 transition-transform duration-200 hidden sm:inline-block" :class="{ 'rotate-180': showEngineMenu }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
                    </svg>
                  </button>
                  <transition name="dropdown">
                    <div v-if="showEngineMenu" class="absolute top-full left-0 sm:left-0 mt-2 bg-white rounded-xl shadow-xl border border-slate-100 z-50 overflow-hidden py-1 sm:min-w-[180px] min-w-[160px]" @click.stop>
                      <div class="px-3 py-1.5 text-xs font-medium text-slate-400 border-b border-slate-50 hidden sm:block">选择搜索引擎</div>
                      <div
                        v-for="engine in searchEngines"
                        :key="engine.key"
                        @click="selectEngine(engine)"
                        class="flex items-center gap-3 px-3 sm:px-4 py-2.5 hover:bg-slate-50 cursor-pointer transition-all duration-150"
                        :class="{ 'bg-primary-50/50': currentEngine.key === engine.key }"
                      >
                        <img v-if="engine.icon" :src="engine.icon" class="w-5 h-5 flex-shrink-0" />
                        <span class="text-sm text-slate-700 whitespace-nowrap font-medium">{{ engine.name }}</span>
                        <span class="text-xs text-slate-400 ml-1 hidden sm:inline">{{ { baidu: '百度搜索', google: 'Google 搜索', bing: '必应搜索' }[engine.key] }}</span>
                        <svg v-if="currentEngine.key === engine.key" class="w-4 h-4 text-primary ml-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                        </svg>
                      </div>
                    </div>
                  </transition>
                </div>
                <input
                  ref="searchInput"
                  v-model="searchQuery"
                  type="text"
                  :placeholder="isMobile ? currentEngine.name + ' 搜索' : '在 ' + currentEngine.name + ' 中搜索'"
                  class="search-input-overlay"
                  @focus="showSearchDropdown = true"
                  @keydown.enter="handleSearch"
                />
                <button
                  v-if="searchQuery"
                  @click="searchQuery = ''"
                  class="absolute right-12 sm:right-14 top-1/2 -translate-y-1/2 text-white/50 hover:text-white transition-colors"
                >
                  <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                  </svg>
                </button>
                <button
                  @click="handleSearch"
                  class="absolute right-1.5 sm:right-2 top-1/2 -translate-y-1/2 w-8 h-8 sm:w-10 sm:h-10 flex items-center justify-center bg-white/10 hover:bg-white/20 rounded-lg transition-colors"
                >
                  <svg class="w-4 h-4 sm:w-5 sm:h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                  </svg>
                </button>
              </div>
              
              <transition name="dropdown">
                <div v-if="showSearchDropdown && (!searchQuery || searchHistory.length > 0 || hotSearches.length > 0)" 
                     class="absolute top-full left-2 right-2 sm:left-1/2 sm:-translate-x-1/2 sm:right-auto mt-2 bg-white/95 backdrop-blur-md rounded-xl shadow-lg border border-white/20 z-50 overflow-hidden sm:w-[550px] max-w-[95vw]">
                  <div v-if="searchHistory.length > 0" class="p-3">
                    <div class="flex items-center justify-between mb-2">
                      <span class="text-xs font-medium text-slate-500 flex items-center gap-1">
                        <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                        </svg>
                        搜索历史
                      </span>
                      <button @click="clearSearchHistory" class="text-xs text-slate-400 hover:text-slate-600">清空</button>
                    </div>
                    <div class="space-y-1">
                      <div
                        v-for="(item, index) in searchHistory"
                        :key="index"
                        class="flex items-center gap-2 px-3 py-2 rounded-lg hover:bg-slate-50 text-sm text-slate-700 transition-colors"
                      >
                        <button
                          @click="searchQuery = item"
                          class="flex-1 flex items-center gap-2 text-left"
                        >
                          <svg class="w-4 h-4 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                          </svg>
                          {{ item }}
                        </button>
                        <button
                          @click="removeSearchHistory(index)"
                          class="p-1 text-slate-400 hover:text-red-500 hover:bg-red-50 rounded transition-colors"
                        >
                          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                          </svg>
                        </button>
                      </div>
                    </div>
                  </div>
                  
                  <div v-if="hotSearches.length > 0" class="p-3 border-t border-slate-100">
                    <span class="text-xs font-medium text-slate-500 flex items-center gap-1 mb-2">
                      <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
                      </svg>
                      热门搜索
                    </span>
                    <div class="flex flex-wrap gap-2">
                      <button
                        v-for="(item, index) in hotSearches"
                        :key="index"
                        @click="searchQuery = item"
                        class="px-3 py-1.5 bg-gradient-to-r from-orange-50 to-red-50 text-orange-600 text-sm rounded-full hover:from-orange-100 hover:to-red-100 transition-colors"
                      >
                        {{ item }}
                      </button>
                    </div>
                  </div>
                </div>
              </transition>
            </div>
          </div>
        </div>
        <div v-if="announcements.length > 0" class="relative overflow-hidden bg-gradient-to-r from-primary-50/80 via-pink-50/80 to-primary-50/80 dark:from-slate-800/95 dark:via-slate-700/95 dark:to-slate-800/95 rounded-lg mb-4 border border-primary-100/50 dark:border-slate-600/50">
           <div class="flex items-center gap-2 px-4 py-2.5">
             <span class="flex items-center gap-1 text-xs font-medium text-primary dark:text-primary-300 whitespace-nowrap flex-shrink-0">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5.882V19.24a1.76 1.76 0 01-3.417.592l-2.147-6.15M18 13a3 3 0 100-6M5.436 13.683A4.001 4.001 0 017 6h1.832c4.1 0 7.625-1.234 9.168-3v14c-1.543-1.766-5.067-3-9.168-3H7a3.988 3.988 0 01-1.564-.317z" />
              </svg>
              <span class="hidden sm:inline">公告</span>
            </span>
            <div class="flex-1 overflow-hidden">
              <div
                class="flex transition-transform duration-500 ease-in-out"
                :style="{ transform: `translateX(-${currentAnnouncement * 100}%)` }"
              >
                <div
                  v-for="(item, index) in announcements"
                  :key="index"
                  class="w-full flex-shrink-0 flex items-center gap-2"
                >
                  <span class="text-sm text-slate-600 dark:text-slate-300 truncate">{{ item.text }}</span>
                  <a
                    v-if="item.url"
                    :href="item.url"
                    target="_blank"
                    class="text-xs text-primary hover:text-primary/80 dark:text-primary-300 dark:hover:text-primary-200 whitespace-nowrap flex-shrink-0 hover:underline"
                  >
                    查看详情 →
                  </a>
                </div>
              </div>
            </div>
            <div v-if="announcements.length > 1" class="flex items-center gap-1.5 flex-shrink-0">
              <button
                @click="prevAnnouncement"
                class="w-6 h-6 flex items-center justify-center rounded-full hover:bg-white/50 dark:hover:bg-slate-700/60 transition-colors text-slate-400 hover:text-primary dark:text-slate-500 dark:hover:text-primary-300"
              >
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
                </svg>
              </button>
              <div class="flex gap-1">
                <span
                  v-for="(_, index) in announcements"
                  :key="index"
                  class="w-1.5 h-1.5 rounded-full transition-all duration-300"
                  :class="index === currentAnnouncement ? 'bg-primary w-3 dark:bg-primary-300' : 'bg-slate-300 dark:bg-slate-600'"
                ></span>
              </div>
              <button
                @click="nextAnnouncement"
                class="w-6 h-6 flex items-center justify-center rounded-full hover:bg-white/50 dark:hover:bg-slate-700/60 transition-colors text-slate-400 hover:text-primary dark:text-slate-500 dark:hover:text-primary-300"
              >
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
                </svg>
              </button>
            </div>
          </div>
        </div>
        <div class="tab-content">
          <div v-if="searchQuery">
            <div v-if="searchResults.length === 0" class="text-center py-20">
              <p class="text-slate-400 text-lg">没有找到相关网站</p>
              <p class="text-slate-400 text-sm mt-1">换个关键词试试吧</p>
            </div>
            <div v-else class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 2xl:grid-cols-6 gap-4">
              <div
                v-for="site in searchResults"
                :key="site.id"
                @click="openSite(site)"
                class="site-card cursor-pointer group"
              >
                <div class="flex items-center gap-2">
                  <div class="w-10 h-10 flex-shrink-0 rounded-lg bg-slate-100 flex items-center justify-center overflow-hidden">
                    <img 
                      v-if="site.icon" 
                      :src="'http://localhost:3001' + site.icon" 
                      :alt="site.title"
                      loading="lazy"
                      class="w-6 h-6 object-contain card-icon"
                      @error="handleIconError(site.id)"
                    />
                    <svg v-if="!site.icon || failedIcons.has(site.id)" class="w-5 h-5 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1" />
                    </svg>
                  </div>
                  <div class="flex-1 min-w-0">
                    <h3 class="text-xs font-medium text-slate-800 leading-tight group-hover:text-primary transition-colors card-title whitespace-normal line-clamp-2" v-html="highlightMatch(site.title, searchQuery)"></h3>
                    <p v-if="site.description" class="text-xs text-slate-500 truncate mt-0.5 card-desc" v-html="highlightMatch(site.description, searchQuery)"></p>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div v-else-if="!activeTab">
            <div class="space-y-8">
              <div
                v-for="category in topCategories"
                :key="category.id"
                :id="'category-' + category.id"
                class="category-section"
              >
                <div class="flex flex-wrap items-center gap-4 mb-4">
                  <h2 class="text-lg font-semibold text-slate-800">
                    {{ category.name }}
                    <span class="text-sm font-normal text-slate-400">({{ getCategorySiteCount(category) }})</span>
                  </h2>
                  
                  <div v-if="category.children?.length > 0" class="flex flex-wrap gap-2">
                    <button
                      @click="toggleSubCategory(category.id, null)"
                      :class="['subcategory-tag', { active: !activeSubCategory || activeSubCategoryParent !== category.id }]"
                    >
                      全部
                    </button>
                    <button
                      v-for="child in category.children"
                      :key="child.id"
                      @click="toggleSubCategory(category.id, child)"
                      :class="['subcategory-tag', { active: activeSubCategory?.id === child.id && activeSubCategoryParent === category.id }]"
                    >
                      {{ child.name }}
                    </button>
                  </div>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 2xl:grid-cols-6 gap-4">
                  <div
                    v-for="site in getSitesForCategoryAll(category)"
                    :key="site.id"
                    @click="openSite(site)"
                    class="site-card cursor-pointer group"
                  >
                    <div class="flex items-center gap-2">
                      <div class="w-10 h-10 flex-shrink-0 rounded-lg bg-slate-100 flex items-center justify-center overflow-hidden">
                        <img
                          v-if="site.icon"
                          :src="getIconUrl(site.icon)"
                          :alt="site.title"
                          loading="lazy"
                          class="w-6 h-6 object-contain"
                          :class="{ 'hidden': failedIcons.has(site.id) }"
                          @error="handleImageError(site.id)"
                        />
                        <svg v-if="!site.icon || failedIcons.has(site.id)" class="w-5 h-5 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1" />
                        </svg>
                      </div>

                      <div class="flex-1 min-w-0">
                        <h3 class="text-xs font-medium text-slate-800 leading-tight group-hover:text-primary transition-colors whitespace-normal line-clamp-2">
                          {{ site.title }}
                        </h3>
                        <p v-if="site.description" class="text-xs text-slate-500 truncate mt-0.5">
                          {{ site.description }}
                        </p>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div v-else>
            <div v-if="currentTabSites.length === 0" class="text-center py-20">
              <p class="text-slate-400 text-lg">这个分类还没有网站呢</p>
            </div>

            <div v-else>
              <div class="flex flex-wrap items-center gap-4 mb-4">
                <h2 class="text-lg font-semibold text-slate-800">
                  {{ activeTab?.name || '全部网站' }}
                  <span class="text-sm font-normal text-slate-400">({{ currentTabSites.length }})</span>
                </h2>
                
                <div v-if="activeTab?.children?.length > 0" class="flex flex-wrap gap-2">
                  <button
                    @click="selectSubCategory(null)"
                    :class="['subcategory-tag', { active: !activeSubCategory }]"
                  >
                    全部
                  </button>
                  <button
                    v-for="child in activeTab.children"
                    :key="child.id"
                    @click="selectSubCategory(child)"
                    :class="['subcategory-tag', { active: activeSubCategory?.id === child.id }]"
                  >
                    {{ child.name }}
                  </button>
                </div>
              </div>

              <div class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 2xl:grid-cols-6 gap-4">
                <div
                  v-for="site in currentTabSites"
                  :key="site.id"
                  @click="openSite(site)"
                  class="site-card cursor-pointer group"
                >
                  <div class="flex items-start gap-3">
                    <div class="w-12 h-12 flex-shrink-0 rounded-xl bg-slate-100 flex items-center justify-center overflow-hidden">
                      <img
                        v-if="site.icon"
                        :src="getIconUrl(site.icon)"
                        :alt="site.title"
                        loading="lazy"
                        class="w-8 h-8 object-contain"
                        :class="{ 'hidden': failedIcons.has(site.id) }"
                        @error="handleImageError(site.id)"
                      />
                      <svg v-if="!site.icon || failedIcons.has(site.id)" class="w-6 h-6 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1" />
                      </svg>
                    </div>

                    <div class="flex-1 min-w-0">
                      <h3 class="font-medium text-slate-800 truncate group-hover:text-primary transition-colors">
                        {{ site.title }}
                      </h3>
                      <p v-if="site.description" class="text-sm text-slate-500 truncate mt-0.5">
                        {{ site.description }}
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      </div>
    </main>

    <button
      v-if="showBackToTop"
      @click="scrollToTop"
      class="fixed bottom-6 right-6 z-50 w-11 h-11 flex items-center justify-center bg-white/90 backdrop-blur-md rounded-2xl shadow-lg border border-slate-100 text-slate-500 hover:text-primary hover:border-primary/20 hover:shadow-xl hover:-translate-y-1 transition-all duration-300"
      title="回到顶部"
    >
      <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 15l7-7 7 7" />
      </svg>
    </button>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import { categoryApi } from '../api/categories'
import { siteApi } from '../api/sites'
import { useSettings, refreshSettings, getImageUrl } from '../composables/useSettings'

const { settings } = useSettings()
const categories = ref([])
const sites = ref([])
const loading = ref(true)
const searchQuery = ref('')
const activeTab = ref(null)
const activeSubCategory = ref(null)
const activeSubCategoryParent = ref(null)
const drawerOpen = ref(false)
const failedIcons = ref(new Set())
const particleCanvas = ref(null)
const isDark = ref(false)
let animationId = null
let particles = []
const activeCategoryId = ref(null)
const showSearchDropdown = ref(false)
const searchHistory = ref([])
const hotSearches = ref(['Google', 'GitHub', 'YouTube', 'Vue', 'React', 'Node.js', 'TypeScript', 'Docker'])
const showBackToTop = ref(false)
const announcements = ref([])
const currentAnnouncement = ref(0)
let announcementTimer = null
const searchContainer = ref(null)
const searchInput = ref(null)
let searchDebounceTimer = null
const debouncedSearchQuery = ref('')
const showEngineMenu = ref(false)
const isMobile = ref(window.innerWidth < 640)

watch(() => settings.announcements, () => {
  currentAnnouncement.value = 0
  parseAnnouncements()
})

function updateIsMobile() {
  isMobile.value = window.innerWidth < 640
}

const searchEngines = [
  {
    key: 'baidu',
    name: '百度',
    url: 'https://www.baidu.com/s?wd=',
    icon: 'data:image/svg+xml,%3Csvg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"%3E%3Cpath fill="%232563eb" d="M4.5 9.5a2.5 2.5 0 1 0 0-5 2.5 2.5 0 0 0 0 5zm7.5 0a2.5 2.5 0 1 0 0-5 2.5 2.5 0 0 0 0 5zm7.5 0a2.5 2.5 0 1 0 0-5 2.5 2.5 0 0 0 0 5zM12 14c-1.5 0-3-.5-4.5-1.5S5 10 5 8.5c0-1 .5-2 1.5-2.5C8 5.5 9.5 6 10.5 7c1 1 1.5 2 1.5 3s.5 2 1.5 3c1 1 2.5 1.5 4 1.5s3-.5 4-1.5c1-1 1.5-2 1.5-3s.5-2 1.5-3c1-1 2.5-1.5 4-1 .5.5 1 1.5 1 2.5 0 1.5-1 3-2.5 4S13.5 14 12 14z"/%3E%3C/svg%3E'
  },
  {
    key: 'google',
    name: 'Google',
    url: 'https://www.google.com/search?q=',
    icon: 'data:image/svg+xml,%3Csvg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"%3E%3Cpath fill="%234285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92a5.06 5.06 0 0 1-2.2 3.32v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.1z"/%3E%3Cpath fill="%2334A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/%3E%3Cpath fill="%23FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/%3E%3Cpath fill="%23EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/%3E%3C/svg%3E'
  },
  {
    key: 'bing',
    name: 'Bing',
    url: 'https://www.bing.com/search?q=',
    icon: 'data:image/svg+xml,%3Csvg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"%3E%3Cpath fill="%2300A4EF" d="M3.5 2.5v17.5l6 3 11-5.5v-5.5l-5.5 2.5v-5.5L9.5 1 3.5 2.5z"/%3E%3C/svg%3E'
  }
]

const currentEngine = ref(searchEngines[0])

function selectEngine(engine) {
  currentEngine.value = engine
  showEngineMenu.value = false
  localStorage.setItem('searchEngine', engine.key)
  searchInput.value?.focus()
}

function loadSavedEngine() {
  const saved = localStorage.getItem('searchEngine')
  if (saved) {
    const engine = searchEngines.find(e => e.key === saved)
    if (engine) {
      currentEngine.value = engine
    }
  }
}

function parseAnnouncements() {
  if (settings.announcements) {
    try {
      const parsed = JSON.parse(settings.announcements)
      announcements.value = Array.isArray(parsed) ? parsed : []
    } catch {
      announcements.value = []
    }
  } else {
    announcements.value = []
  }
  startAnnouncementTimer()
}

function startAnnouncementTimer() {
  stopAnnouncementTimer()
  if (announcements.value.length > 1) {
    announcementTimer = setInterval(() => {
      nextAnnouncement()
    }, 4000)
  }
}

function stopAnnouncementTimer() {
  if (announcementTimer) {
    clearInterval(announcementTimer)
    announcementTimer = null
  }
}

function prevAnnouncement() {
  currentAnnouncement.value = currentAnnouncement.value === 0
    ? announcements.value.length - 1
    : currentAnnouncement.value - 1
  startAnnouncementTimer()
}

function nextAnnouncement() {
  currentAnnouncement.value = currentAnnouncement.value === announcements.value.length - 1
    ? 0
    : currentAnnouncement.value + 1
  startAnnouncementTimer()
}

function handleClickOutside(event) {
  if (searchContainer.value && !searchContainer.value.contains(event.target)) {
    showSearchDropdown.value = false
    showEngineMenu.value = false
  }
}

function loadSearchHistory() {
  const history = localStorage.getItem('searchHistory')
  if (history) {
    searchHistory.value = JSON.parse(history)
  }
}

function saveSearchHistory(query) {
  if (!query.trim()) return
  const index = searchHistory.value.indexOf(query)
  if (index > -1) {
    searchHistory.value.splice(index, 1)
  }
  searchHistory.value.unshift(query)
  if (searchHistory.value.length > 10) {
    searchHistory.value = searchHistory.value.slice(0, 10)
  }
  localStorage.setItem('searchHistory', JSON.stringify(searchHistory.value))
}

function removeSearchHistory(index) {
  searchHistory.value.splice(index, 1)
  localStorage.setItem('searchHistory', JSON.stringify(searchHistory.value))
}

function clearSearchHistory() {
  searchHistory.value = []
  localStorage.removeItem('searchHistory')
}

function highlightMatch(text, query) {
  if (!query.trim() || !text) return text
  const regex = new RegExp(`(${query.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')})`, 'gi')
  return text.replace(regex, '<mark class="bg-yellow-200 text-yellow-900 px-0.5 rounded">$1</mark>')
}

// 搜索防抖
let debounceTimer = null
watch(searchQuery, (newVal) => {
  clearTimeout(debounceTimer)
  debounceTimer = setTimeout(() => {
    debouncedSearchQuery.value = newVal
  }, 300)
})

// 键盘快捷键 Ctrl+K 聚焦搜索框
function handleKeyboardShortcut(event) {
  if ((event.ctrlKey || event.metaKey) && event.key === 'k') {
    event.preventDefault()
    searchInput.value?.focus()
  }
  if (event.key === 'Escape') {
    showSearchDropdown.value = false
    searchInput.value?.blur()
  }
}

const topCategories = computed(() => {
  return categories.value
})

const searchResults = computed(() => {
  if (!debouncedSearchQuery.value.trim()) return []
  const query = debouncedSearchQuery.value.toLowerCase()
  return sites.value.filter(site => 
    site.title.toLowerCase().includes(query) ||
    site.description?.toLowerCase().includes(query)
  )
})

const currentTabSites = computed(() => {
  let filtered = sites.value

  if (activeTab.value) {
    const categoryIds = [activeTab.value.id]
    if (activeTab.value.children) {
      activeTab.value.children.forEach(child => {
        categoryIds.push(child.id)
        if (child.children) {
          child.children.forEach(grandchild => {
            categoryIds.push(grandchild.id)
          })
        }
      })
    }

    if (activeSubCategory.value) {
      const subIds = [activeSubCategory.value.id]
      if (activeSubCategory.value.children) {
        activeSubCategory.value.children.forEach(child => {
          subIds.push(child.id)
        })
      }
      filtered = filtered.filter(site => subIds.includes(site.categoryId))
    } else {
      filtered = filtered.filter(site => categoryIds.includes(site.categoryId))
    }
  }

  if (searchQuery.value.trim()) {
    const query = searchQuery.value.toLowerCase()
    filtered = filtered.filter(site =>
      site.title.toLowerCase().includes(query) ||
      site.description?.toLowerCase().includes(query) ||
      site.url.toLowerCase().includes(query)
    )
  }

  return filtered.sort((a, b) => a.sortOrder - b.sortOrder)
})

function getCategorySiteCount(category) {
  const categoryIds = [category.id]
  if (category.children) {
    category.children.forEach(child => {
      categoryIds.push(child.id)
      if (child.children) {
        child.children.forEach(grandchild => {
          categoryIds.push(grandchild.id)
        })
      }
    })
  }
  
  return sites.value.filter(site => categoryIds.some(id => siteBelongsToCategory(site, id))).length
}

function siteBelongsToCategory(site, categoryId) {
  if (site.categoryId === categoryId) return true
  if (site.categoryIds) {
    try {
      const ids = JSON.parse(site.categoryIds)
      return ids.includes(categoryId)
    } catch {
      return false
    }
  }
  return false
}

function getSitesForCategoryAll(category) {
  let filtered = sites.value

  const categoryIds = [category.id]
  if (category.children) {
    category.children.forEach(child => {
      categoryIds.push(child.id)
      if (child.children) {
        child.children.forEach(grandchild => {
          categoryIds.push(grandchild.id)
        })
      }
    })
  }

  if (activeSubCategory.value && activeSubCategoryParent.value === category.id) {
    const subIds = [activeSubCategory.value.id]
    if (activeSubCategory.value.children) {
      activeSubCategory.value.children.forEach(child => {
        subIds.push(child.id)
      })
    }
    filtered = filtered.filter(site => subIds.some(id => siteBelongsToCategory(site, id)))
  } else {
    filtered = filtered.filter(site => categoryIds.some(id => siteBelongsToCategory(site, id)))
  }

  if (searchQuery.value.trim()) {
    const query = searchQuery.value.toLowerCase()
    filtered = filtered.filter(site =>
      site.title.toLowerCase().includes(query) ||
      site.description?.toLowerCase().includes(query) ||
      site.url.toLowerCase().includes(query)
    )
  }

  return filtered.sort((a, b) => a.sortOrder - b.sortOrder)
}

function getIconUrl(icon) {
  if (!icon) return ''
  if (icon.startsWith('http')) return icon
  return getImageUrl(icon)
}

function handleImageError(siteId) {
  failedIcons.value.add(siteId)
}

function openSite(site) {
  siteApi.click(site.id).catch(err => console.error('Click tracking failed:', err))
  window.open(site.url, '_blank', 'noopener,noreferrer')
}

function selectTab(category) {
  activeTab.value = category
  activeSubCategory.value = null
  activeSubCategoryParent.value = null
}

function selectSubCategory(subcategory) {
  activeSubCategory.value = subcategory
}

function toggleSubCategory(parentId, subcategory) {
  if (activeSubCategory?.id === subcategory?.id && activeSubCategoryParent.value === parentId) {
    activeSubCategory.value = null
    activeSubCategoryParent.value = null
  } else {
    activeSubCategory.value = subcategory
    activeSubCategoryParent.value = parentId
  }
}

function scrollToCategory(category) {
  activeTab.value = null
  activeSubCategory.value = null
  activeSubCategoryParent.value = null
  
  if (category) {
    activeCategoryId.value = category.id
    setTimeout(() => {
      const element = document.getElementById('category-' + category.id)
      if (element) {
        element.scrollIntoView({ behavior: 'smooth', block: 'start' })
      }
    }, 50)
  } else {
    activeCategoryId.value = null
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}

function openDrawer() {
  drawerOpen.value = true
}

function closeDrawer() {
  drawerOpen.value = false
}

function toggleTheme() {
  isDark.value = !isDark.value
  if (isDark.value) {
    document.body.classList.add('dark')
    localStorage.setItem('theme', 'dark')
  } else {
    document.body.classList.remove('dark')
    localStorage.setItem('theme', 'light')
  }
}

function initParticles() {
  const canvas = particleCanvas.value
  if (!canvas) return
  
  const ctx = canvas.getContext('2d')
  canvas.width = window.innerWidth
  canvas.height = window.innerHeight
  
  const particleCount = Math.floor((canvas.width * canvas.height) / 15000)
  
  particles = []
  for (let i = 0; i < particleCount; i++) {
    particles.push({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height,
      size: Math.random() * 3 + 1,
      speedX: (Math.random() - 0.5) * 0.5,
      speedY: (Math.random() - 0.5) * 0.5,
      opacity: Math.random() * 0.5 + 0.2,
      hue: 320 + Math.random() * 30
    })
  }
  
  function animate() {
    ctx.clearRect(0, 0, canvas.width, canvas.height)
    
    particles.forEach(particle => {
      particle.x += particle.speedX
      particle.y += particle.speedY
      
      if (particle.x < 0 || particle.x > canvas.width) particle.speedX *= -1
      if (particle.y < 0 || particle.y > canvas.height) particle.speedY *= -1
      
      ctx.beginPath()
      ctx.arc(particle.x, particle.y, particle.size, 0, Math.PI * 2)
      ctx.fillStyle = `hsla(${particle.hue}, 70%, 70%, ${particle.opacity})`
      ctx.fill()
      
      ctx.beginPath()
      ctx.arc(particle.x, particle.y, particle.size * 2, 0, Math.PI * 2)
      ctx.fillStyle = `hsla(${particle.hue}, 60%, 75%, ${particle.opacity * 0.3})`
      ctx.fill()
    })
    
    particles.forEach((p1, i) => {
      particles.slice(i + 1).forEach(p2 => {
        const dx = p1.x - p2.x
        const dy = p1.y - p2.y
        const distance = Math.sqrt(dx * dx + dy * dy)
        
        if (distance < 120) {
          ctx.beginPath()
          ctx.moveTo(p1.x, p1.y)
          ctx.lineTo(p2.x, p2.y)
          ctx.strokeStyle = `hsla(320, 60%, 70%, ${0.1 * (1 - distance / 120)})`
          ctx.lineWidth = 0.5
          ctx.stroke()
        }
      })
    })
    
    animationId = requestAnimationFrame(animate)
  }
  
  animate()
}

function handleResize() {
  updateIsMobile()
  const canvas = particleCanvas.value
  if (canvas) {
    canvas.width = window.innerWidth
    canvas.height = window.innerHeight
  }
}

function onScroll() {
  showBackToTop.value = window.scrollY > 400
}

function scrollToTop() {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

onMounted(async () => {
  try {
    const [categoriesRes, sitesRes] = await Promise.all([
      categoryApi.getTree(),
      siteApi.getAll(),
      refreshSettings()
    ])
    categories.value = categoriesRes.data
    sites.value = sitesRes.data
    loading.value = false
  } catch (error) {
    console.error('Failed to load data:', error)
    loading.value = false
  }
  
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme === 'dark') {
    isDark.value = true
    document.body.classList.add('dark')
  }
  
  loadSavedEngine()
  loadSearchHistory()
  parseAnnouncements()
  initParticles()
  window.addEventListener('resize', handleResize)
  window.addEventListener('scroll', onScroll, { passive: true })
  document.addEventListener('click', handleClickOutside)
  document.addEventListener('keydown', handleKeyboardShortcut)
})

function handleSearch() {
  if (searchQuery.value.trim()) {
    saveSearchHistory(searchQuery.value.trim())
    showSearchDropdown.value = false
    // 使用当前搜索引擎打开搜索
    const searchUrl = currentEngine.value.url + encodeURIComponent(searchQuery.value.trim())
    window.open(searchUrl, '_blank', 'noopener,noreferrer')
  }
}

onUnmounted(() => {
  stopAnnouncementTimer()
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
  clearTimeout(debounceTimer)
  window.removeEventListener('resize', handleResize)
  window.removeEventListener('scroll', onScroll)
  document.removeEventListener('click', handleClickOutside)
  document.removeEventListener('keydown', handleKeyboardShortcut)
})
</script>

<style scoped>
.dropdown-enter-active,
.dropdown-leave-active {
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.dropdown-enter-from,
.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-6px) scale(0.96);
}

.search-input {
  width: 100%;
  padding: 8px 12px 8px 36px;
  background: #f1f5f9;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  color: #334155;
  outline: none;
  transition: all 0.2s;
}

.search-input:focus {
  background: #fff;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.search-input::placeholder {
  color: #94a3b8;
}

.search-input-dark {
  width: 100%;
  padding: 12px 16px 12px 44px;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 12px;
  font-size: 16px;
  color: #fff;
  outline: none;
  transition: all 0.2s;
}

.search-input-dark:focus {
  background: rgba(255, 255, 255, 0.25);
  border-color: rgba(255, 255, 255, 0.5);
  box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.1);
}

.search-input-dark::placeholder {
  color: rgba(255, 255, 255, 0.7);
}

.search-input-overlay {
  width: 100%;
  padding: 14px 120px 14px 100px;
  background: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 24px;
  font-size: 15px;
  color: #fff;
  outline: none;
  transition: all 0.3s;
}

@media (max-width: 639px) {
  .search-input-overlay {
    padding: 12px 88px 12px 42px;
    font-size: 14px;
    border-radius: 20px;
  }
}

.search-input-overlay:focus {
  background: rgba(0, 0, 0, 0.4);
  border-color: rgba(255, 255, 255, 0.3);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
}

.search-input-overlay::placeholder {
  color: rgba(255, 255, 255, 0.5);
}

.search-engine-btn {
  padding: 4px 12px;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 12px;
  font-size: 12px;
  color: rgba(255, 255, 255, 0.7);
  cursor: pointer;
  transition: all 0.2s;
}

.search-engine-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  color: #fff;
}

.tab-content {
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 16px;
  background: #fff;
}

.category-nav-btn {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  padding: 8px 12px;
  text-align: left;
  background: transparent;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  color: #64748b;
  cursor: pointer;
  transition: all 0.2s;
}

.category-nav-btn:hover {
  background: #f1f5f9;
  color: #334155;
}

.category-nav-btn.active {
  background: #dbeafe;
  color: #2563eb;
  font-weight: 500;
}

.nav-count {
  font-size: 12px;
  color: #94a3b8;
  background: #f1f5f9;
  padding: 2px 8px;
  border-radius: 10px;
}

.category-nav-btn.active .nav-count {
  background: #2563eb;
  color: #fff;
}

.subcategory-tag {
  padding: 4px 12px;
  background: #f1f5f9;
  border: none;
  border-radius: 20px;
  font-size: 12px;
  color: #64748b;
  cursor: pointer;
  transition: all 0.2s;
}

.subcategory-tag:hover {
  background: #e2e8f0;
}

.subcategory-tag.active {
  background: #2563eb;
  color: #fff;
}

.site-card {
  padding: 8px;
  background: #fff;
  border-radius: 8px;
  border: 1px solid #e2e8f0;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

@media (min-width: 640px) {
  .site-card {
    padding: 12px;
    border-radius: 12px;
  }
}

.site-card:hover {
  border-color: #f472b6;
  box-shadow: 0 12px 24px rgba(244, 114, 182, 0.15), 0 4px 8px rgba(0, 0, 0, 0.08);
  transform: translateY(-3px) scale(1.02);
}

.site-card:hover .card-icon {
  transform: scale(1.15);
  filter: drop-shadow(0 4px 8px rgba(244, 114, 182, 0.3));
}

.site-card:hover .card-title {
  color: #db2777;
}

.card-icon {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.card-title {
  transition: color 0.3s ease;
}

.skeleton-section {
  animation: fadeIn 0.5s ease;
}

.skeleton-banner {
  position: relative;
  width: 100%;
  margin-bottom: 6px;
}

.skeleton-banner-image {
  width: 100%;
  height: 200px;
  background: linear-gradient(90deg, #e2e8f0 25%, #cbd5e1 50%, #e2e8f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 12px;
}

@media (min-width: 640px) {
  .skeleton-banner-image {
    height: 300px;
  }
}

@media (min-width: 768px) {
  .skeleton-banner-image {
    height: 400px;
  }
}

@media (min-width: 1024px) {
  .skeleton-banner-image {
    height: 500px;
  }
}

.skeleton-search-wrapper {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 95%;
  max-width: 900px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
}

.skeleton-site-name {
  width: 200px;
  height: 28px;
  background: linear-gradient(90deg, rgba(255,255,255,0.3) 25%, rgba(255,255,255,0.5) 50%, rgba(255,255,255,0.3) 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 8px;
}

.skeleton-search-box {
  width: 100%;
  height: 48px;
  background: linear-gradient(90deg, rgba(0,0,0,0.2) 25%, rgba(0,0,0,0.3) 50%, rgba(0,0,0,0.2) 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 24px;
}

.skeleton-title {
  width: 120px;
  height: 24px;
  background: linear-gradient(90deg, #f1f5f9 25%, #e2e8f0 50%, #f1f5f9 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 6px;
  margin-bottom: 16px;
}

.skeleton-card {
  padding: 12px;
  background: #fff;
  border-radius: 12px;
  border: 1px solid #e2e8f0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.skeleton-icon {
  width: 48px;
  height: 48px;
  background: linear-gradient(90deg, #f1f5f9 25%, #e2e8f0 50%, #f1f5f9 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 12px;
}

.skeleton-text {
  width: 100%;
  height: 12px;
  background: linear-gradient(90deg, #f1f5f9 25%, #e2e8f0 50%, #f1f5f9 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 4px;
}

.skeleton-text-sm {
  width: 80%;
}

.skeleton-text-xs {
  width: 60%;
  height: 10px;
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

@keyframes pulse {
  0%, 100% { opacity: 0.5; }
  50% { opacity: 1; }
}

body.dark {
  --bg-color: #0f172a;
  --bg-card: #1e293b;
  --bg-card-hover: #334155;
  --text-primary: #f8fafc;
  --text-secondary: #94a3b8;
  --text-muted: #64748b;
  --border-color: #334155;
  --border-hover: #f472b6;
}

.dark .min-h-screen {
  background: linear-gradient(135deg, #0f172a 0%, #1e1b4b 50%, #0f172a 100%);
}

.dark .site-card {
  background: linear-gradient(145deg, #1e293b 0%, #0f172a 100%);
  border-color: #334155;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3);
}

.dark .site-card:hover {
  background: linear-gradient(145deg, #334155 0%, #1e293b 100%);
  border-color: #f472b6;
  box-shadow: 0 12px 24px rgba(244, 114, 182, 0.15), 0 4px 8px rgba(0, 0, 0, 0.3);
}

.dark .site-card:hover .card-icon {
  filter: drop-shadow(0 4px 8px rgba(244, 114, 182, 0.4));
}

.dark .site-card .card-title {
  color: #ffffff;
}

.dark .site-card .card-desc {
  color: #e2e8f0;
}

.dark .tab-content {
  background: rgba(30, 41, 59, 0.8);
  border-color: #334155;
  backdrop-filter: blur(10px);
}

.dark .tab-content h2 {
  color: #ffffff;
}

.dark .tab-content h2 span {
  color: #e2e8f0;
}

.dark .category-nav-btn {
  color: #ffffff;
}

.dark .category-nav-btn:hover {
  background: #334155;
  color: #ffffff;
}

.dark .category-nav-btn.active {
  background: linear-gradient(135deg, #f472b6 0%, #ec4899 100%);
  color: #fff;
}

.dark .nav-count {
  background: #334155;
  color: #ffffff;
}

.dark .category-nav-btn.active .nav-count {
  background: rgba(255, 255, 255, 0.2);
  color: #fff;
}

.dark .subcategory-tag {
  background: #334155;
  color: #ffffff;
}

.dark .subcategory-tag:hover {
  background: #475569;
  color: #ffffff;
}

.dark .subcategory-tag.active {
  background: linear-gradient(135deg, #f472b6 0%, #ec4899 100%);
  color: #fff;
}

.dark .search-input {
  background: #1e293b;
  color: #ffffff;
  border-color: #334155;
}

.dark .search-input:focus {
  border-color: #f472b6;
}

.dark .search-input::placeholder {
  color: #94a3b8;
}

.dark header {
  background: rgba(15, 23, 42, 0.95);
  border-color: #334155;
  backdrop-filter: blur(10px);
}

.dark header .text-slate-600,
.dark header .text-slate-800,
.dark header .text-slate-500 {
  color: #ffffff;
}

.dark aside {
  background: rgba(15, 23, 42, 0.95);
  border-color: #334155;
  backdrop-filter: blur(10px);
}

.dark aside h2 {
  color: #ffffff;
}

.dark .particle-canvas {
  opacity: 0.3;
}

.dark .text-slate-400,
.dark .text-slate-500,
.dark .text-slate-600,
.dark .text-slate-700,
.dark .text-slate-800 {
  color: #ffffff;
}

/* 手机端搜索引擎菜单适配 */
@media (max-width: 639px) {
  .search-input-overlay {
    padding-left: 52px;
    padding-right: 100px;
    font-size: 14px;
    height: 48px;
  }

  .search-engine-btn {
    padding: 2px 8px;
    font-size: 11px;
  }

  .search-engine-btn svg {
    width: 14px;
    height: 14px;
  }

  /* 引擎选择菜单在手机上全屏宽度 */
  .search-engine-menu-mobile {
    position: fixed !important;
    left: 50% !important;
    right: auto !important;
    top: auto !important;
    transform: translateX(-50%) !important;
    width: 90vw !important;
    max-width: 300px !important;
    min-width: unset !important;
  }

  /* 引擎菜单项在手机上更大点击区域 */
  .search-engine-menu-mobile .engine-item {
    padding: 12px 16px !important;
  }

  .search-engine-menu-mobile .engine-item span {
    font-size: 14px !important;
  }

  .search-engine-menu-mobile .engine-item img {
    width: 20px !important;
    height: 20px !important;
  }
}

</style>
