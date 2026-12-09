<script setup lang="ts">
import { computed } from 'vue'
import * as echarts from 'echarts'
import EChart from '@/components/echarts/EChart.vue'

interface LineDataItem {
  name: string
  value: number
}

const props = defineProps<{
  data?: LineDataItem[]
}>()

// 参考截图：2018‑2022 增加值（亿元）模拟数据
const defaultData: LineDataItem[] = [
  { name: '2018', value: 115.9 },
  { name: '2019', value: 126 },
  { name: '2020', value: 123 },
  { name: '2021', value: 125 },
  { name: '2022', value: 121 }
]

const chartData = computed(() => props.data ?? defaultData)

const option = computed(() => {
  const xAxisData = chartData.value.map((item) => item.name)
  const seriesData = chartData.value.map((item) => item.value)

  // 纵轴范围按实际数据计算；有负值时向下扩展，避免被 min:0 截掉
  const nums = seriesData.filter((v) => Number.isFinite(v)) as number[]
  const dataMin = nums.length ? Math.min(...nums) : 0
  const dataMax = nums.length ? Math.max(...nums) : 0
  const hasNegative = nums.some((v) => v < 0)
  const span = Math.max(dataMax - dataMin, 1)
  const yMin = hasNegative ? Math.floor(dataMin - span * 0.15) : 0
  const yMax = Math.ceil(Math.max(dataMax, 0) + span * 0.15)

  const opt = {
    backgroundColor: 'transparent',
    tooltip: {
      trigger: 'axis',
      backgroundColor: 'rgba(0,24,53,0.75)',
      textStyle: { color: '#ffffff', fontSize: 40 },
      formatter: '{b}<br/>增加值：{c}亿元'
    },
    grid: {
      left: '3%',
      right: '4%',
      bottom: '10%',
      top: '14%',
      containLabel: true
    },
    xAxis: {
      type: 'category',
      data: xAxisData,
      axisLabel: {
        color: 'rgba(214, 238, 255, 0.6)',
        fontSize: 28,
        rotate: 35
      },
      axisLine: {
        lineStyle: { color: 'rgba(120, 200, 255, 0.4)' }
      },
      axisTick: { show: false }
    },
    yAxis: {
      type: 'value',
      name: '单位：亿元',
      nameTextStyle: { color: 'rgba(214, 238, 255, 0.6)', fontSize: 28 },
      splitLine: {
        lineStyle: { color: 'rgba(120, 200, 255, 0.2)' }
      },
      min: yMin,
      max: yMax,
      axisLabel: { color: 'rgba(214, 238, 255, 0.6)', fontSize: 28 },
      axisLine: { show: false }
    },
    series: [
      {
        name: '增加值',
        type: 'line',
        smooth: true,
        symbol: 'circle',
        symbolSize: 10,
        lineStyle: {
          color: '#b14cff',
          width: 3
        },
        itemStyle: {
          color: '#b14cff'
        },
        // 0 轴基准线，负值区间看得更清楚
        markLine: {
          silent: true,
          symbol: 'none',
          data: [{ yAxis: 0 }],
          lineStyle: { color: 'rgba(140, 210, 255, 0.55)', width: 1, type: 'dashed' },
          label: { show: false }
        },
        data: seriesData
      }
    ]
  }
  return JSON.parse(JSON.stringify(opt))
})
</script>

<template>
  <EChart :option="option" height="360px" />
</template>
