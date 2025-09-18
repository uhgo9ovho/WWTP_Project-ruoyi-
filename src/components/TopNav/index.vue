<template>
  <el-menu
    :default-active="activeMenu"
    mode="horizontal"
    @select="handleSelect"
    :ellipsis="false"
  >
    <template v-for="(item, index) in topMenus">
      <el-menu-item :style="{'--theme': theme}" :index="item.path" :key="index" v-if="index < visibleNumber">
        <svg-icon
        v-if="item.meta && item.meta.icon && item.meta.icon !== '#'"
        :icon-class="item.meta.icon" />
        {{ item.meta.title }}
      </el-menu-item>
    </template>

    <!-- 顶部菜单超出数量折叠 -->
    <el-sub-menu :style="{'--theme': theme}" index="more" v-if="topMenus.length > visibleNumber">
      <template #title>更多菜单</template>
      <template v-for="(item, index) in topMenus">
        <el-menu-item
          :index="item.path"
          :key="index"
          v-if="index >= visibleNumber">
        <svg-icon
          v-if="item.meta && item.meta.icon && item.meta.icon !== '#'"
          :icon-class="item.meta.icon"/>
        {{ item.meta.title }}
        </el-menu-item>
      </template>
    </el-sub-menu>
  </el-menu>
</template>

<script setup>
import { constantRoutes } from "@/router"
import { isHttp } from '@/utils/validate'
import useAppStore from '@/store/modules/app'
import useSettingsStore from '@/store/modules/settings'
import usePermissionStore from '@/store/modules/permission'
import { watch } from "vue"

// 顶部栏初始数
const visibleNumber = ref(null)
// 当前激活菜单的 index
const currentIndex = ref(null)
// 隐藏侧边栏路由
const hideList = ['/index', '/user/profile']

const appStore = useAppStore()
const settingsStore = useSettingsStore()
const permissionStore = usePermissionStore()
const route = useRoute()
const router = useRouter()

// 主题颜色
const theme = computed(() => settingsStore.theme)
// 所有的路由信息
const routers = computed(() => permissionStore.topbarRouters)

// 强制刷新标识
const forceUpdate = ref(0)

// 监听 TopNavList 变化
watch(() => appStore.TopNavList, (val) => { 
  if (val.length > 0) { 
    console.log('TopNavList 有数据，触发菜单过滤:', val)
    // 强制触发 topMenus 重新计算
    forceUpdate.value++
  }
}, {deep: true, immediate: true})
// 顶部显示菜单
const topMenus = computed(() => {
  // 依赖 forceUpdate 来强制触发重新计算
  forceUpdate.value
  
  let topMenus = []
  
  routers.value.map((menu) => {
    if (menu.hidden !== true) {
      // 兼容顶部栏一级菜单内部跳转
      if (menu.path === '/' && menu.children) {
          topMenus.push(menu.children[0])
      } else {
          topMenus.push(menu)
      }
    }
  })
  
  // 如果 TopNavList 有值，根据标题过滤菜单
  if (appStore.TopNavList && appStore.TopNavList.length > 0) {
    console.log('根据 TopNavList 过滤菜单:', appStore.TopNavList)
    topMenus = topMenus.filter(menu => {
      const title = menu.meta?.title
      return appStore.TopNavList.includes(title) || title === '返回首页'
    })
    console.log('过滤后的菜单:', topMenus.map(m => m.meta?.title))
  }
  
  return topMenus
})

// 设置子路由
const childrenMenus = computed(() => {
  let childrenMenus = []
  routers.value.map((router) => {
    for (let item in router.children) {
      if (router.children[item].parentPath === undefined) {
        if(router.path === "/") {
          router.children[item].path = "/" + router.children[item].path
        } else {
          if(!isHttp(router.children[item].path)) {
            // 修复路径拼接，避免双斜杠
            const parentPath = router.path.endsWith('/') ? router.path.slice(0, -1) : router.path
            const childPath = router.children[item].path.startsWith('/') ? router.children[item].path.slice(1) : router.children[item].path
            router.children[item].path = parentPath + "/" + childPath
          }
        }
        router.children[item].parentPath = router.path
      }
      childrenMenus.push(router.children[item])
    }
  })
  return constantRoutes.concat(childrenMenus)
})

// 默认激活的菜单
const activeMenu = computed(() => {
  const path = route.path
  
  let activePath = path
  if (path !== undefined && path.lastIndexOf("/") > 0 && hideList.indexOf(path) === -1) {
    const tmpPath = path.substring(1, path.length)
    if (!route.meta.link) {
      activePath = "/" + tmpPath.substring(0, tmpPath.indexOf("/"))
    }
  } else if(!route.children) {
    activePath = path
  }
  
  // 只在菜单已经稳定且不在切换过程中时进行额外匹配
  // 通过检查计算出的路径是否精确匹配来判断
  const exactMatch = topMenus.value.some(menu => menu.path === activePath)
  
  if (!exactMatch && topMenus.value.length > 0) {
    // 只进行简单的路径前缀匹配，避免复杂的子菜单查找
    const prefixMatch = topMenus.value.find(menu => {
      return path.startsWith(menu.path) && menu.path !== '/'
    })
    
    if (prefixMatch) {
      activePath = prefixMatch.path
    }
  }
  
  return activePath
})

// 监听路由变化，控制侧边栏显示隐藏
watch(
  () => route.path,
  (path) => {
    let activePath = path
    
    // 如果路径在隐藏列表中，直接隐藏侧边栏
    if (hideList.indexOf(path) !== -1) {
      appStore.toggleSideBarHide(true)
      activePath = path
    } else if (path && path.lastIndexOf("/") > 0) {
      // 多层级路径，需要智能提取父路径
      // 对于 /Management/SystemManagement/xxx 这样的路径
      // 我们需要提取 /Management/SystemManagement
      const segments = path.split('/').filter(segment => segment !== '')
      
      if (segments.length >= 2) {
        // 对于三层或更多层的路径，取前两层作为父路径
        if (segments.length >= 3) {
          activePath = '/' + segments.slice(0, 2).join('/')
        } else {
          // 对于两层路径，取第一层
          activePath = '/' + segments[0]
        }
      }
    } else {
      // 一级路径
      activePath = path
    }
    
    // 由 activeRoutes 决定是否显示侧边栏（除了隐藏列表中的路径）
    if (hideList.indexOf(path) === -1) {
      activeRoutes(activePath)
    }
  },
  { immediate: true }
)


function setVisibleNumber() {
  const width = document.body.getBoundingClientRect().width / 3
  visibleNumber.value = 10
  // visibleNumber.value = parseInt(width / 85)
}

function handleSelect(key, keyPath) {
  currentIndex.value = key
  const route = routers.value.find(item => item.path === key)
  
  // 特殊处理：点击“返回首页”时清除导航模式
  const menuItem = childrenMenus.value.find(item => item.path === key)
  if (menuItem && menuItem.meta && menuItem.meta.title === '返回首页') {
    router.push({ path: '/index' })
    return
  }
  
  if (isHttp(key)) {
    // http(s):// 路径新窗口打开
    window.open(key, "_blank")
  } else if (!route || !route.children) {
    // 没有子路由路径内部打开
    const routeMenu = childrenMenus.value.find(item => item.path === key)
    if (routeMenu && routeMenu.query) {
      let query = JSON.parse(routeMenu.query)
      router.push({ path: key, query: query })
    } else {
      router.push({ path: key })
    }
    appStore.toggleSideBarHide(true)
  } else {
    // 显示左侧联动菜单
    activeRoutes(key)
    appStore.toggleSideBarHide(false)
    
    // 新增：自动跳转到第一个子模块
    const childRoutes = getChildRoutes(key)
    if (childRoutes.length > 0) {
      const firstChild = childRoutes[0]
      console.log('TopNav: 自动跳转到第一个子模块:', firstChild.path)
      
      if (firstChild.query) {
        let query = JSON.parse(firstChild.query)
        router.push({ path: firstChild.path, query: query })
      } else {
        router.push({ path: firstChild.path })
      }
    }
  }
}

// 新增：获取指定父路径的子路由
function getChildRoutes(parentKey) {
  let routes = []
  const normalizedKey = parentKey.endsWith('/') ? parentKey : parentKey + '/'
  
  if (childrenMenus.value && childrenMenus.value.length > 0) {
    childrenMenus.value.forEach((item) => {
      const normalizedParentPath = item.parentPath && item.parentPath.endsWith('/') ? item.parentPath : (item.parentPath || '') + '/'
      
      if (normalizedKey === normalizedParentPath) {
        routes.push(item)
      }
    })
  }
  
  return routes
}

function activeRoutes(key) {
  let routes = []
  
  if (childrenMenus.value && childrenMenus.value.length > 0) {
    childrenMenus.value.map((item) => {
      // 改进匹配逻辑：处理末尾斜杠问题
      const normalizedKey = key.endsWith('/') ? key : key + '/'
      const normalizedParentPath = item.parentPath && item.parentPath.endsWith('/') ? item.parentPath : (item.parentPath || '') + '/'
      
      if (normalizedKey === normalizedParentPath || (key === "index" && "" === item.path)) {
        routes.push(item)
      }
    })
  }
  
  if(routes.length > 0) {
    permissionStore.setSidebarRouters(routes)
    // 有子路由时显示侧边栏
    appStore.toggleSideBarHide(false)
  } else {
    // 没有子路由时隐藏侧边栏
    appStore.toggleSideBarHide(true)
  }
  return routes
}

onMounted(() => {
  const savedList = JSON.parse(sessionStorage.getItem('navigationMode'))
  if (savedList) {
    appStore.setTopNavList(savedList)
  }
  
  window.addEventListener('resize', setVisibleNumber)
  setVisibleNumber()
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', setVisibleNumber)
})

</script>

<style lang="scss">
.topmenu-container.el-menu--horizontal > .el-menu-item {
  float: left;
  line-height: 50px !important;
  color: #999093;
  padding: 0 5px !important;
  margin: 0 10px !important;
}

.topmenu-container.el-menu--horizontal > .el-menu-item.is-active, .el-menu--horizontal > .el-sub-menu.is-active .el-submenu__title {
  background: #F2F4FF !important;
  border-bottom: 2px solid #{'var(--theme)'} !important;
  color: #967CFD !important;
}

/* sub-menu item */
.topmenu-container.el-menu--horizontal > .el-sub-menu .el-sub-menu__title {
  float: left;
  line-height: 50px !important;
  color: #999093 !important;
  padding: 0 5px !important;
  margin: 0 10px !important;
}

/* 背景色隐藏 */
.topmenu-container.el-menu--horizontal>.el-menu-item:not(.is-disabled):focus, .topmenu-container.el-menu--horizontal>.el-menu-item:not(.is-disabled):hover, .topmenu-container.el-menu--horizontal>.el-submenu .el-submenu__title:hover {
  background: #F2F4FF !important;
  color: #967CFD !important;
}

/* 图标右间距 */
.topmenu-container .svg-icon {
  margin-right: 4px;
}

/* topmenu more arrow */
.topmenu-container .el-sub-menu .el-sub-menu__icon-arrow {
  position: static;
  vertical-align: middle;
  margin-left: 8px;
  margin-top: 0px;
}


</style>
