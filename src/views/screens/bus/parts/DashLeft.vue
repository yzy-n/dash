<script setup lang="ts">
import { computed, ref } from 'vue'
import ParkingBarChart from '../charts/ParkingBarChart.vue'
import ProgressBarChart from '../charts/ProgressBarChart.vue'
import type { BusScreenData } from '../types'

const parkingTab = ref<'ratio' | 'plan'>('ratio')
const props = defineProps<{
  data: BusScreenData
}>()

const currentParkingChart = computed(() => {
  if (parkingTab.value === 'plan') {
    return {
      xData: props.data.parkingPlanXData,
      yData: props.data.parkingPlanYData,
      unit: '个'
    }
  }

  return {
    xData: props.data.parkingRatioXData,
    yData: props.data.parkingRatioYData,
    unit: '万个'
  }
})
</script>

<template>
  <div class="traffic-wrapper">
    <!-- 左上：城区停车场现状分析 -->
    <div class="panel panel-parking">
      <div class="panel-title">城区停车场现状分析</div>
      <!-- Tab切换 -->
      <div class="tabs">
        <button
          class="tab"
          :class="{ 'tab--active': parkingTab === 'ratio' }"
          @click="parkingTab = 'ratio'"
        >
          停车位比例
        </button>
        <button
          class="tab"
          :class="{ 'tab--active': parkingTab === 'plan' }"
          @click="parkingTab = 'plan'"
        >
          停车位规划
        </button>
      </div>
      <!-- 柱状图区域 -->
      <div class="chart-box">
        <ParkingBarChart
          :x-data="currentParkingChart.xData"
          :y-data="currentParkingChart.yData"
          :unit="currentParkingChart.unit"
        />
      </div>
      <!-- 需求进度条 -->
      <!-- 需求模块区域 -->
      <div class="demand-wrap">
        <!-- 左侧竖排文字需求 -->
        <div class="demand-title">需求</div>
        <div class="progress-list">
          <!-- 需求进度：数据来自 /parking 的 parkingLevelRates -->
          <div
            class="progress-item"
            v-for="(item, index) in data.parkingDemandLevels"
            :key="`${item.name}-${index}`"
          >
            <div class="progress-text">
              <div>{{ item.name }}</div>
              <div>({{ item.target }}车位/车)</div>
            </div>
            <div class="progress-bar">
              <ProgressBarChart
                :percent="item.percent"
                :color-type="index === 0 ? 'green' : 'blue'"
              />
            </div>
            <div class="progress-percent">{{ item.percent }} %</div>
          </div>
        </div>
      </div>
    </div>

    <!-- 右上：本年度道路封闭预警 -->
    <div class="panel panel-road">
      <div class="panel-title">本年度道路封闭预警</div>
      <!-- 顶部统计 -->
      <div class="stat-row">
        <div class="stat-item">
          未开始 <span class="num red">{{ data.roadCloseSummary.pending }}</span
          >处
        </div>
        <div class="stat-item">
          进行中 <span class="num orange">{{ data.roadCloseSummary.processing }}</span
          >处
        </div>
        <div class="stat-item">
          已完成 <span class="num green">{{ data.roadCloseSummary.finished }}</span
          >处
        </div>
      </div>
      <!-- 道路表格：表头固定，仅内容区滚动 -->
      <div class="table-wrap">
        <div class="table-row head">
          <span>道路名称</span>
          <span>封闭路段</span>
          <span>起止时间</span>
        </div>
        <div class="table-body">
          <div class="table-row" v-for="item in data.roadCloseList" :key="item.roadName">
            <span>{{ item.roadName }}</span>
            <span>{{ item.startPoint }} - {{ item.endPoint }}</span>
            <span>{{ item.time }}</span>
          </div>
          <div v-if="!data.roadCloseList.length" class="table-row">
            <span>暂无数据</span>
            <span></span>
            <span></span>
          </div>
        </div>
      </div>
    </div>

    <!-- 左下：拥堵分析 -->
    <div class="panel panel-congestion">
      <div class="panel-title panel-title--congestion">拥堵分析</div>
      <!-- 拥堵统计 -->
      <div class="stat-row">
        <div class="stat-item">
          严重拥堵 <span class="num red">{{ data.congestionSummary.severe }}</span
          >处
        </div>
        <div class="stat-item">
          中度拥堵 <span class="num orange">{{ data.congestionSummary.moderate }}</span
          >处
        </div>
        <div class="stat-item">
          轻度拥堵 <span class="num yellow">{{ data.congestionSummary.light }}</span
          >处
        </div>
      </div>
      <!-- 拥堵列表 -->
      <div class="congest-list">
        <div
          class="congest-item"
          v-for="(item, index) in data.congestionList"
          :key="`${item.pos}-${index}`"
        >
          <div class="warning-light-icon">🚨</div>
          <span class="congest-pos">· 拥堵位置：{{ item.pos }}</span>
          <span
            >· 拥堵级别：<span class="level-tag">{{ item.level }}</span></span
          >
          <span>· 开始时间：{{ item.start }}</span>
          <span>· 预计缓解时间：{{ item.end }}</span>
        </div>
        <div v-if="!data.congestionList.length" class="congest-item">
          <div class="warning-light-icon"></div>
          <span>暂无数据</span>
          <span></span>
          <span></span>
          <span></span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 全局外层容器布局 2行2列网格 */
.traffic-wrapper {
  width: 100%;
  height: 100%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: 1fr 1fr;
  gap: 24px;
  padding: 16px;
  box-sizing: border-box;
}

/* 面板通用样式 与你左侧大屏视觉统一 */
.panel {
  position: relative;
  overflow: hidden;
  border-radius: 14px;
  padding: 90px 30px 30px;
  background: url('@/assets/img/leftBg.png') no-repeat center center;
  background-size: 100% 100%;
  border: 1px solid rgba(90, 200, 255, 0.18);
  color: rgba(214, 238, 255, 0.84);
  display: flex;
  flex-direction: column;
}

/*
 * 这两个卡片很宽，直接 100% 100% 拉伸底图会把标题斜切拉变形。
 * 头部单独用九宫格只拉伸中间直边，左侧标题区保持原始比例。
 */
/* 用去掉头部的基础底图，避免和九宫格头部叠出重影 */
.panel.title-bg-custom {
  background-image:
    linear-gradient(180deg, rgba(6, 27, 72, 0.6), rgba(4, 16, 44, 0.6)),
    url('@/assets/img/panelBody.png') !important;
}

.panel.title-bg-custom > * {
  z-index: 2;
}

.panel.title-bg-custom::after {
  content: '';
  position: absolute;
  left: 0;
  right: 0;
  top: 0;
  height: 113px;
  z-index: 1;
  pointer-events: none;
  border-style: solid;
  border-width: 113px 40px 0 calc(var(--title-slice, 820) * 1px);
  border-image-source: var(--title-bg);
  border-image-slice: 110 40 0 var(--title-slice, 820);
  border-image-repeat: stretch;
}

.panel-parking {
  grid-row: 1 / 2;
  grid-column: 1 / 2;
}
.panel-road {
  grid-row: 1 / 2;
  grid-column: 2 / 3;
}
.panel-congestion {
  grid-row: 2 / 3;
  grid-column: 1 / 3;
  /* 这张图是按卡片实际尺寸导出的，直接铺满卡片；不再叠加/拉伸原 leftBg */
  background:
    url('@/assets/img/busCongestionBg.png') center center / 100% 100% no-repeat,
    linear-gradient(180deg, #071c3a 0%, #041124 100%);
}

/* 面板标题 复用你原有样式 */
.panel-title {
  position: absolute;
  top: 0px;
  left: 2px;
  height: 76px;
  min-width: 430px;
  padding: 0 56px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 60px;
  font-family: 'Microsoft YaHei', 'PingFang SC', 'Noto Sans SC', sans-serif;
  font-weight: 700;
  letter-spacing: 2px;
  color: rgba(240, 251, 255, 0.96);
  text-shadow:
    0 0 8px rgba(120, 220, 255, 0.85),
    0 0 18px rgba(0, 164, 255, 0.55);
}
.panel-title--congestion {
  left: -80px;
}
/* Tab标签样式 完全复用左侧 */
.tabs {
  width: 100%;
  display: flex;
  justify-content: center;
  gap: 18px;
  margin: 6px 0 18px;
}
.tab {
  height: 64px;
  min-width: 300px;
  padding: 0 26px;
  border: none;
  outline: none;
  background-color: transparent;
  appearance: none;
  color: #ffffff;
  font-size: 34px;
  font-weight: 700;
  line-height: 64px;
  text-align: center;
  cursor: pointer;
  font-family: 'Noto Sans SC', 'Microsoft YaHei', sans-serif;
  letter-spacing: 2px;
}
.tab--active {
  color: #eaf4ff;
}

/* 柱状图模拟区域（实际替换ECharts容器） */
.chart-box {
  flex: 1;
  position: relative;
}
.chart-tip {
  position: absolute;
  top: 0;
  left: 0;
  font-size: 16px;
  color: rgba(214, 238, 255, 0.6);
}
.bar-chart-demo {
  height: 100%;
  display: flex;
  align-items: flex-end;
  justify-content: space-around;
  padding-top: 30px;
  box-sizing: border-box;
}
.bar-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  width: 60px;
  position: relative;
}
.bar {
  width: 36px;
  background: linear-gradient(to top, #ffaa00, #fff266);
  border-radius: 4px 4px 0 0;
}
.bar-label {
  font-size: 14px;
  text-align: center;
  white-space: nowrap;
}
.hover-tip {
  position: absolute;
  top: -60px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(6, 18, 48, 0.9);
  border: 1px solid rgba(89, 194, 255, 0.12);
  padding: 6px 10px;
  font-size: 14px;
  white-space: nowrap;
}

/* 需求进度条 */
/* 需求外层横向容器 */
.demand-wrap {
  display: flex;
  align-items: center;
  gap: 26px;
  margin-top: 24px;
}

/* 左侧竖排大字 需求 */
.demand-title {
  height: 252px;
  line-height: 252px;
  margin-left: 20px;
  padding-left: 20px;
  font-size: 52px;
  border-left: 14px solid #00a8ff;
  font-weight: bold;
  color: rgba(236, 242, 255, 0.96);
  letter-spacing: 6px;
  text-shadow: 0 0 14px rgba(0, 162, 255, 0.65);
  flex-shrink: 0;
}

/* 右侧两行进度列表 */
.progress-list {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 42px;
}

/* 单行三栏布局：文字 + 进度条 + 百分比 */
.progress-item {
  display: grid;
  grid-template-columns: 230px 1fr 190px;
  align-items: center;
  gap: 24px;
}

/* 左侧两行描述文字 */
.progress-text {
  font-size: 38px;
  color: rgba(234, 240, 255, 0.93);
  line-height: 1.45;
}

/* 进度条容器，高度交给子组件控制 */
.progress-bar {
  width: 97%;
  height: 26px;
  margin-top: -73px;
  margin-right: -20px;
}

/* 右侧百分比发光文字 */
.progress-percent {
  width: 190px;
  font-size: 33px;
  font-weight: bold;
  color: #46e2f1;
  text-shadow: 0 0 14px rgba(70, 226, 241, 0.65);
  text-align: center;
  margin-right: 20px;
  white-space: nowrap;
}

/* 顶部统计行 */
.stat-row {
  display: flex;
  gap: 60px;
  margin-bottom: 20px;
  font-size: 40px;
  /* 新增居中 */
  justify-content: center;
  width: 100%;
  margin-top: 80px;
  margin-bottom: 60px;
}
.num {
  font-size: 48px;
  font-weight: bold;
  margin-left: 6px;
}
.num.red {
  color: #ff4444;
  text-shadow: 0 0 8px #ff444480;
}
.num.orange {
  color: #ff9922;
  text-shadow: 0 0 8px #ff992280;
}
.num.green {
  color: #33dd77;
  text-shadow: 0 0 8px #33dd7780;
}
.num.yellow {
  color: #ffdd22;
  text-shadow: 0 0 8px #ffdd2280;
}

/* 表格：表头固定，内容区独立滚动 */
.table-wrap {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 10px;
  min-height: 0;
  overflow: hidden;
  max-height: 590px;
}

/* 表头在滚动区之外，右侧补 8px 与内容区预留的滚动条宽度对齐 */
.table-row.head {
  flex: none;
  padding-right: 22px;
  background: rgba(20, 30, 75, 0.55);
  border-color: rgba(89, 194, 255, 0.28);
  font-weight: bold;
  color: rgba(234, 240, 255, 0.95);
}

/* 内容滚动区 */
.table-body {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
  overflow-y: auto;
  overflow-x: hidden;
  /* 预留滚动条位置，保证表头与内容列上下对齐 */
  scrollbar-gutter: stable;
  scrollbar-width: thin;
  scrollbar-color: rgba(78, 184, 255, 0.55) rgba(10, 40, 90, 0.35);
}
.table-body::-webkit-scrollbar {
  width: 8px;
}
.table-body::-webkit-scrollbar-track {
  background: rgba(10, 40, 90, 0.35);
  border-radius: 4px;
}
.table-body::-webkit-scrollbar-thumb {
  background: rgba(78, 184, 255, 0.55);
  border-radius: 4px;
}
.table-body::-webkit-scrollbar-thumb:hover {
  background: rgba(78, 184, 255, 0.85);
}

.table-row {
  flex: none;
  display: grid;
  grid-template-columns: 1fr 1.6fr 0.8fr;
  align-items: center;
  padding: 12px 14px;
  background: rgba(6, 18, 48, 0.58);
  border: 1px solid rgba(89, 194, 255, 0.12);
  font-size: 32px;
}

/* 拥堵分析 */
/* 拥堵分析列表容器 */
.congest-list {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8px; /* 缩小行间距，原来12px→8px */
  min-height: 0;
  overflow: auto;
  max-height: 520px;
}

/* 单行布局：压缩图标列宽度，放大字体 */
.congest-item {
  display: grid;
  grid-template-columns: 48px 2fr 1fr 1fr 1fr; /* 图标列60→48px缩小 */
  align-items: center;
  padding: 62px 16px; /* 缩小上下内边距 */
  background: rgba(4, 22, 60, 0.55);
  border: 1px solid rgba(80, 180, 255, 0.16);
  font-size: 32px; /* 文字放大 26→32px */
  color: rgba(220, 240, 255, 0.9);
  gap: 10px; /* 列之间间距缩小 */
}

/* 拥堵位置列已加宽，直接展示全文 */
.congest-pos {
  min-width: 1500px;
}

/* 缩小CSS警灯尺寸 */
.warning-light-icon {
  width: 46px;
  height: 46px;
  margin: 0 auto;
  position: relative;
  filter: drop-shadow(0 0 8px rgba(255, 50, 50, 0.7));
}

/* 高亮文字同步放大 */
.level-tag {
  font-weight: bold;
  font-size: 34px;
  color: #ffdd22;
  text-shadow: 0 0 8px rgba(255, 220, 34, 0.5);
}
</style>
