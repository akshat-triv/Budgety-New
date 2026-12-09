<script setup lang="ts">
import { Pie, type ChartComponentRef } from 'vue-chartjs';
import { Chart as ChartJS, Title, Tooltip, Legend, ArcElement } from 'chart.js';
import { useDark, useResizeObserver } from '@vueuse/core';
import { computed, nextTick, ref, watch } from 'vue';

ChartJS.register(Title, Tooltip, Legend, ArcElement);

type PieChartProps = {
  dataLabel: string;
  data: Array<number>;
  labels: Array<string>;
};

const props = defineProps<PieChartProps>();

const isDark = useDark();
const chartTextColor = ref('#6b7380');
const chartWrapper = ref<HTMLElement | null>(null);
const chartRef = ref<ChartComponentRef<'pie'> | null>(null);

const syncChartTheme = async () => {
  await nextTick();
  chartTextColor.value =
    getComputedStyle(document.documentElement)
      .getPropertyValue('--vt-c-text-2')
      .trim() || '#6b7380';
};

watch(isDark, syncChartTheme, { immediate: true });

function resizeChart() {
  nextTick(() => {
    chartRef.value?.chart?.resize();
  });
}

useResizeObserver(chartWrapper, resizeChart);

const data = computed(() => {
  return {
    labels: props.labels,
    datasets: [
      {
        label: props.dataLabel,
        data: props.data,
        backgroundColor: [
          '#42b883',
          '#3b8eed',
          '#ffc517',
          '#ed3c50',
          '#de41e0',
          '#34495e',
          '#6D214F',
        ],
        hoverOffset: 4,
      },
    ],
  };
});

const chartOptions = computed(() => ({
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      labels: {
        color: chartTextColor.value,
      },
    },
  },
}));
</script>

<template>
  <div ref="chartWrapper" class="chart-wrapper">
    <Pie
      ref="chartRef"
      :options="chartOptions"
      :data="data"
      :key="chartTextColor"
    />
    <span v-if="!props.data.length" class="no-data-message">
      No data available
    </span>
  </div>
</template>

<style lang="scss" scoped>
.chart-wrapper {
  position: relative;
  width: 100%;
  height: 26rem;
  padding: 0 1.2rem;
}

.no-data-message {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: var(--vt-c-text-2);
  font-style: italic;
  pointer-events: none;
}

@media screen and (max-width: 768px) {
  .chart-wrapper {
    height: 28rem;
  }
}
</style>
