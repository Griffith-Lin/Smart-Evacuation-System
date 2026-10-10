<template>
  <div class="page realtime-page">
    <div class="page-header">
      <div>
        <div class="page-title-text">{{ tr("指示灯实时数据") }}</div>
        <div class="page-subtitle">{{ tr("单设备实时折线图，连接后端 /api/ws/device-data 获取实时传感器数据") }}</div>
      </div>
      <div class="header-actions">
        <el-tag :type="connected ? 'success' : 'info'">{{ connected ? tr("WS 已连接") : tr("WS 未连接") }}</el-tag>
        <el-button :type="connected ? 'danger' : 'primary'" @click="toggleWs">{{ connected ? tr("断开连接") : tr("连接 WS") }}</el-button>
      </div>
    </div>

    <div class="panel toolbar">
      <el-form inline>
        <el-form-item :label='tr("设备 MAC")'>
          <el-select v-model="selectedMac" filterable clearable style="width:420px" :placeholder='tr("请选择一个指示灯 MAC")'>
            <el-option v-for="item in sensors" :key="item.macAddress" :label="`${item.macAddress}${item.address ? ` · ${item.address}` : ''}`" :value="item.macAddress" />
          </el-select>
        </el-form-item>
        <el-form-item :label='tr("显示字段")'>
          <el-checkbox-group v-model="selectedMetrics" class="metric-check-group">
            <el-checkbox v-for="item in metricOptions" :key="item.value" :label="item.value">{{ item.label }}</el-checkbox>
          </el-checkbox-group>
        </el-form-item>
      </el-form>
    </div>

    <div class="stats-grid">
      <div v-for="card in cards" :key="card.label" class="iot-card stat-card">
        <div class="stat-label">{{ card.label }}</div>
        <div class="stat-value" :style="{ color: card.color }">{{ card.value }}</div>
      </div>
    </div>

    <div class="panel chart-panel">
      <div class="panel-header">
        <span class="panel-title">{{ tr("实时折线图") }}</span>
        <span class="panel-sub">{{ tr("当前设备：") }}{{ selectedMac || tr("未选择") }} {{ tr("· 已显示") }} {{ selectedMetrics.length }} {{ tr("项 · 最近") }} {{ rows.length }} {{ tr("条") }}</span>
      </div>
      <div ref="chartRef" class="chart-box" />
    </div>

    <div class="panel">
      <div class="panel-header">
        <span class="panel-title">{{ tr("最新数据") }}</span>
        <span class="panel-sub">{{ tr("仅展示当前订阅设备的最新值") }}</span>
      </div>
      <el-descriptions :column="4" border>
        <el-descriptions-item :label='tr("时间")'>{{ latest.time || '—' }}</el-descriptions-item>
        <el-descriptions-item :label='tr("MAC 地址")'>{{ latest.macAddress || '—' }}</el-descriptions-item>
        <el-descriptions-item :label='tr("温度")'>{{ latest.temp ?? '—' }}</el-descriptions-item>
        <el-descriptions-item :label='tr("湿度")'>{{ latest.humidity ?? '—' }}</el-descriptions-item>
        <el-descriptions-item label="AQI">
          <span>{{ latest.aqi ?? '—' }}</span>
          <el-tag 
            v-if="latest.aqi != null && latest.aqi !== ''" 
            size="small" 
            :type="aqiTagType(latest.aqi)" 
            style="margin-left:8px"
          >
            {{ aqiText(latest.aqi) }}
          </el-tag>
        </el-descriptions-item>
        <el-descriptions-item label="eCO2">{{ latest.eco2 ?? '—' }}</el-descriptions-item>
        <el-descriptions-item label="TVOC">{{ latest.tvoc ?? '—' }}</el-descriptions-item>
        <el-descriptions-item :label='tr("电量")'>{{ latest.electricity ?? '—' }}</el-descriptions-item>
      </el-descriptions>
      
      <!-- AQI 等级说明 -->
      <div v-if="latest.aqi != null && latest.aqi !== ''" style="margin-top:8px;padding:8px;background:#f5f7fa;border-radius:4px;font-size:12px;">
        <strong>{{ tr("AQI 空气质量等级：") }}</strong>
        <el-tag size="small" type="success" style="margin:0 4px">{{ tr("1=优 🌿") }}</el-tag>
        <el-tag size="small" type="" style="margin:0 4px">{{ tr("2=良 😊") }}</el-tag>
        <el-tag size="small" type="warning" style="margin:0 4px">{{ tr("3=中 😐") }}</el-tag>
        <el-tag size="small" type="danger" style="margin:0 4px">{{ tr("4=差 😷") }}</el-tag>
        <el-tag size="small" type="danger" plain style="margin:0 4px">{{ tr("5=不健康 ☠️") }}</el-tag>
      </div>
    </div>
  </div>
</template>

<script setup>
import { useI18n } from '@/locales'
const { t: tr, language: uiLanguage } = useI18n()

import { computed, nextTick, onMounted, onUnmounted, ref, watch } from 'vue'
import * as echarts from 'echarts'
import { ElMessage } from 'element-plus'
import { listSensors } from '@/api/sensor'

const WS_URL = `${location.protocol === 'https:' ? 'wss' : 'ws'}://${location.host}/api/ws/device-data`
const MQTT_WS_URL = `${location.protocol === 'https:' ? 'wss' : 'ws'}://42.193.218.29:8083/mqtt`
const MAX_POINTS = 40

const sensors = ref([])
const selectedMac = ref('')
const selectedMetrics = ref(['temp', 'humidity', 'aqi', 'eco2', 'tvoc', 'electricity'])
const connected = ref(false)
const rows = ref([])
const electricityLatest = ref(null)
const chartRef = ref(null)
let ws = null
let mqttClient = null
let chart = null
let resizeHandler = null

const metricOptions = [
  { get label() { return tr("温度") }, value: 'temp', color: '#ef4444', unit: '°C' },
  { get label() { return tr("湿度") }, value: 'humidity', color: '#3b82f6', unit: '%' },
  { label: 'AQI', value: 'aqi', color: '#f59e0b', unit: '' },
  { label: 'eCO2', value: 'eco2', color: '#8b5cf6', unit: 'ppm' },
  { label: 'TVOC', value: 'tvoc', color: '#10b981', unit: 'ppb' },
  { get label() { return tr("电量") }, value: 'electricity', color: '#06b6d4', unit: '' }
]

const latest = computed(() => rows.value[0] || {})
const cards = computed(() => {
  return [
    { get label() { return tr("当前设备") }, value: selectedMac.value || tr("未选择"), color: '#6366f1' },
    { get label() { return tr("在线流状态") }, value: connected.value ? tr("实时接入中") : tr("未连接"), color: connected.value ? '#22c55e' : '#94a3b8' },
    { get label() { return tr("消息条数") }, value: rows.value.length, color: '#f59e0b' }
  ]
})

function aqiText(aqi) {
  const levelMap = {
    get 1() { return tr("优") },
    get 2() { return tr("良") },
    get 3() { return tr("中") },
    get 4() { return tr("差") },
    get 5() { return tr("不健康") }
  }
  return levelMap[aqi] || tr("未知")
}

function aqiTagType(aqi) {
  const colorMap = {
    1: 'success',
    2: '',
    3: 'warning',
    4: 'danger',
    5: 'danger'
  }
  return colorMap[aqi] || 'info'
}

function normalizeMessage(message) {
  const mac = Object.keys(message || {})[0]
  const data = mac ? message[mac] || {} : {}
  const sensors = data.sensors || {}
  const gas = sensors.gas || {}
  const humidity = sensors.humidity || {}
  const thermal = sensors.thermal || {}
  return {
    time: new Date().toLocaleTimeString(),
    macAddress: mac || '--',
    temp: data.temp ?? humidity.temperature ?? thermal.t_avg ?? null,
    humidity: data.hum ?? humidity.humidity ?? null,
    aqi: data.AQI ?? gas.aqi ?? null,
    eco2: data.ECO2 ?? gas.eco2 ?? null,
    tvoc: data.TVOC ?? gas.tvoc ?? null,
    electricity: electricityLatest.value ?? data.electricity ?? null
  }
}
function initChart() {
  if (!chartRef.value) return
  chart = echarts.init(chartRef.value, null, { renderer: 'canvas' })
  resizeHandler = () => chart?.resize()
  window.addEventListener('resize', resizeHandler)
  renderChart()
}
function renderChart() {
  if (!chart) return
  const enabledMetrics = metricOptions.filter(item => selectedMetrics.value.includes(item.value))
  chart.setOption({
    backgroundColor: 'transparent',
    grid: { top: 24, right: 20, bottom: 32, left: 48 },
    tooltip: {
      trigger: 'axis',
      backgroundColor: '#131e34',
      borderColor: '#1e3456',
      textStyle: { color: '#e2e8f0', fontSize: 12 }
    },
    legend: {
      top: 0,
      textStyle: { color: '#94a3b8', fontSize: 12 }
    },
    xAxis: {
      type: 'category',
      data: rows.value.map(item => item.time).reverse(),
      axisLine: { lineStyle: { color: '#1e3456' } },
      axisLabel: { color: '#64748b', fontSize: 11 }
    },
    yAxis: {
      type: 'value',
      axisLabel: { color: '#64748b', fontSize: 11 },
      splitLine: { lineStyle: { color: '#1e345633' } }
    },
    series: enabledMetrics.map(item => ({
      name: item.label,
      type: 'line',
      smooth: true,
      symbol: 'circle',
      symbolSize: 6,
      data: rows.value.map(row => row[item.value] ?? null).reverse(),
      lineStyle: { color: item.color, width: 3 },
      itemStyle: { color: item.color }
    }))
  })
}
function sendSubscribe() {
  if (!ws || ws.readyState !== WebSocket.OPEN || !selectedMac.value) return
  ws.send(JSON.stringify({ subscribe: [selectedMac.value] }))
}
function connect() {
  if (!selectedMac.value) {
    ElMessage.warning(tr("请先选择一个设备"))
    return
  }
  if (ws) ws.close()
  if (mqttClient) {
    mqttClient.end(true)
    mqttClient = null
  }
  ws = new WebSocket(WS_URL)
  ws.onopen = () => {
    connected.value = true
    sendSubscribe()
    connectMqtt()
  }
  ws.onmessage = (event) => {
    try {
      const row = normalizeMessage(JSON.parse(event.data))
      if (row.macAddress !== selectedMac.value) return
      rows.value.unshift(row)
      rows.value = rows.value.slice(0, MAX_POINTS)
      renderChart()
    } catch {
      // ignore invalid message
    }
  }
  ws.onerror = () => ElMessage.error(tr("WebSocket 连接失败"))
  ws.onclose = () => {
    connected.value = false
    ws = null
  }
}
function loadMqttLib() {
  return new Promise((resolve) => {
    if (window.mqtt) {
      resolve(window.mqtt)
      return
    }
    const script = document.createElement('script')
    script.src = '/mqtt.min.js'
    script.onload = () => resolve(window.mqtt)
    script.onerror = () => resolve(null)
    document.head.appendChild(script)
  })
}

async function connectMqtt() {
  const mqttLib = await loadMqttLib()
  if (!mqttLib) return
  mqttClient = mqttLib.connect(MQTT_WS_URL, {
    clientId: 'web_elight_' + Math.random().toString(16).slice(2),
    username: 'indicator_light',
    password: 'indicator_light',
    reconnectPeriod: 3000,
    connectTimeout: 10000
  })
  mqttClient.on('connect', () => {
    mqttClient.subscribe('indicator_light/data', { qos: 0 })
  })
  mqttClient.on('message', (topic, payload) => {
    try {
      const msg = JSON.parse(payload.toString())
      const mac = Object.keys(msg)[0]
      if (mac !== selectedMac.value) return
      const d = msg[mac] || {}
      electricityLatest.value = d.electricity ?? null
      if (rows.value.length) {
        rows.value[0].electricity = d.electricity ?? null
        renderChart()
      }
    } catch {
      // ignore invalid message
    }
  })
  mqttClient.on('error', () => {})
}
function toggleWs() {
  if (connected.value) {
    ws?.close()
    if (mqttClient) {
      mqttClient.end(true)
      mqttClient = null
    }
  } else {
    connect()
  }
}
async function loadSensors() {
  const res = await listSensors()
  sensors.value = res?.list ?? res ?? []
  if (!selectedMac.value && sensors.value.length) selectedMac.value = sensors.value[0].macAddress
}

watch(selectedMac, (val, oldVal) => {
  if (val === oldVal) return
  rows.value = []
  electricityLatest.value = null
  renderChart()
  if (connected.value && val) connect()
})
watch(selectedMetrics, () => renderChart(), { deep: true })

watch(uiLanguage, () => renderChart())

onMounted(async () => {
  await loadSensors()
  await nextTick()
  initChart()
})
onUnmounted(() => {
  ws?.close()
  if (mqttClient) {
    mqttClient.end(true)
    mqttClient = null
  }
  window.removeEventListener('resize', resizeHandler)
  chart?.dispose()
})
</script>

<style scoped>
.realtime-page { gap: 16px; }
.page-subtitle { margin-top: 6px; font-size: 12px; color: var(--el-text-color-secondary); }
.header-actions { display: flex; align-items: center; gap: 12px; }
.toolbar { padding-bottom: 4px; }
.stats-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; }
.stat-card { padding: 18px; min-width: 350px; }
.stat-label { font-size: 12px; color: var(--el-text-color-secondary); margin-bottom: 10px; }
.stat-value { font-size: 24px; font-weight: 700; word-break: break-all; }
.chart-panel { display: flex; flex-direction: column; }
.chart-box { height: 420px; }
@media (max-width: 1200px) { .stats-grid { grid-template-columns: 1fr; } }
</style>
