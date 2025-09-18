<template>
  <div
    :class="classObj"
    class="app-wrapper"
    :style="{ '--current-color': theme }"
  >
    <div
      v-if="device === 'mobile' && sidebar.opened"
      class="drawer-bg"
      @click="handleClickOutside"
    />
    
    <!-- 顶部导航栏，包含 logo -->
    <div class="header-container" v-show="isShowNavbar">
      <navbar @setLayout="setLayout" />
    </div>
    
    <!-- 主体内容区，包含侧边栏和内容 -->
    <div class="body-container"  :class="{'isShowNavbar' : !isShowNavbar}">
      <!-- 侧边栏（仅菜单） -->
      <sidebar v-if="!sidebar.hide" class="sidebar-container" />
      
      <!-- 主内容区 -->
      <div
        :class="{ hasTagsView: needTagsView, sidebarHide: sidebar.hide }"
        class="main-container"
      >
        <!-- <tags-view v-if="needTagsView" /> -->
        <app-main />
        <settings ref="settingRef" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { useWindowSize } from "@vueuse/core";
import Sidebar from "./components/Sidebar/index.vue";
import { AppMain, Navbar, Settings, TagsView } from "./components";
import useAppStore from "@/store/modules/app";
import useSettingsStore from "@/store/modules/settings";
import { computed, watch } from "vue";
import { useRoute, useRouter } from 'vue-router'
const settingsStore = useSettingsStore();
const theme = computed(() => settingsStore.theme);
const sideTheme = computed(() => settingsStore.sideTheme);
const sidebar = computed(() => useAppStore().sidebar);
const device = computed(() => useAppStore().device);
const needTagsView = computed(() => settingsStore.tagsView);
const fixedHeader = computed(() => settingsStore.fixedHeader);
const router = useRouter();
const classObj = computed(() => ({
  hideSidebar: !sidebar.value.opened,
  openSidebar: sidebar.value.opened,
  withoutAnimation: sidebar.value.withoutAnimation,
  mobile: device.value === "mobile",
}));

const { width, height } = useWindowSize();
const WIDTH = 992; // refer to Bootstrap's responsive design

watch(
  () => device.value,
  () => {
    if (device.value === "mobile" && sidebar.value.opened) {
      useAppStore().closeSideBar({ withoutAnimation: false });
    }
  }
);
const isShowNavbar = computed(() => {
  return router.currentRoute.value.fullPath != "/index";
});
watchEffect(() => {
  if (width.value - 1 < WIDTH) {
    useAppStore().toggleDevice("mobile");
    useAppStore().closeSideBar({ withoutAnimation: true });
  } else {
    useAppStore().toggleDevice("desktop");
  }
});

function handleClickOutside() {
  useAppStore().closeSideBar({ withoutAnimation: false });
}

const settingRef = ref(null);
function setLayout() {
  settingRef.value.openSetting();
}
</script>

<style lang="scss" scoped>
@use "@/assets/styles/mixin.scss" as mix;
@use "@/assets/styles/variables.module.scss" as vars;

.app-wrapper {
  @include mix.clearfix;
  position: relative;
  height: 100vh;
  width: 100%;
  display: flex;
  flex-direction: column;
  margin: 0;
  padding: 0;

  &.mobile.openSidebar {
    position: fixed;
    top: 0;
  }
}

.header-container {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1002; /* 高于侧边栏 */
  background: var(--navbar-bg);
  margin: 0;
  padding: 0;
}
.isShowNavbar {
  margin-top: 0 !important;
}
.body-container {
  display: flex;
  flex: 1;
  margin-top: 50px; /* 顶部导航栏高度 */
  
  .sidebar-container {
    flex-shrink: 0;
  }
  
  .main-container {
    flex: 1;
    min-width: 0; /* 允许内容区域缩小 */
    
    &.sidebarHide {
      /* 侧边栏隐藏时的样式 */
    }
  }
}

.drawer-bg {
  background: #000;
  opacity: 0.3;
  width: 100%;
  top: 0;
  height: 100%;
  position: absolute;
  z-index: 999;
}

/* 移动端适配 */
.mobile {
  .body-container {
    .main-container {
      margin-left: 0px;
    }

    .sidebar-container {
      transition: transform .28s;
      width: vars.$base-sidebar-width !important;
    }

    &.hideSidebar {
      .sidebar-container {
        pointer-events: none;
        transition-duration: 0.3s;
        transform: translate3d(-(vars.$base-sidebar-width), 0, 0);
      }
    }
  }
}

.withoutAnimation {
  .body-container .main-container,
  .body-container .sidebar-container {
    transition: none;
  }
}
</style>