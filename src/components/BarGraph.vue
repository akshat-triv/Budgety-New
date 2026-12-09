<script lang="ts" setup>
import { Bar } from 'vue-chartjs';
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale,
} from 'chart.js';
import { useDark } from '@vueuse/core';
import { computed, nextTick, ref, watch } from 'vue';

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale
);

type BarGraphProps = {
  dataLabel: Array<string>;
  data: Array<Array<number>>;
  labels: Array<string>;
};

const props = defineProps<BarGraphProps>();

const isDark = useDark();
const chartTextColor = ref('#6b7380');
const chartGridColor = ref('#d4dae3');

const syncChartTheme = async () => {
  await nextTick();
  const styles = getComputedStyle(document.documentElement);
  chartTextColor.value =
    styles.getPropertyValue('--vt-c-text-2').trim() || '#6b7380';
  chartGridColor.value =
    styles.getPropertyValue('--vt-c-divider').trim() || '#d4dae3';
};

watch(isDark, syncChartTheme, { immediate: true });

const chartData = computed(() => {
  const datasets = [];

  if (props.data[1])
    datasets.push({
      label: props.dataLabel[1],
      data: props.data[1],
      backgroundColor: '#3489db',
      hoverOffset: 4,
    });

  if (props.data[0])
    datasets.push({
      label: props.dataLabel[0],
      data: props.data[0],
      backgroundColor: '#f39c12',
      hoverOffset: 4,
    });

  if (props.data[2])
    datasets.push({
      label: props.dataLabel[2],
      data: props.data[2],
      backgroundColor: '#42b883',
      hoverOffset: 4,
    });

  if (props.data[3])
    datasets.push({
      label: props.dataLabel[3],
      data: props.data[3],
      backgroundColor: '#8e44ad',
      hoverOffset: 4,
    });

  return {
    labels: props.labels,
    datasets,
  };
});

const chartOptions = computed(() => ({
  responsive: false,
  maintainAspectRatio: true,
  plugins: {
    legend: {
      labels: {
        color: chartTextColor.value,
      },
    },
  },
  scales: {
    x: {
      ticks: { color: chartTextColor.value },
      grid: { color: chartGridColor.value },
      border: { color: chartGridColor.value },
    },
    y: {
      ticks: { color: chartTextColor.value },
      grid: { color: chartGridColor.value },
      border: { color: chartGridColor.value },
    },
  },
}));
</script>

<template>
  <div class="chart-wrapper">
    <Bar
      id="my-chart-id"
      :options="chartOptions"
      :data="chartData"
      :key="`${chartTextColor}-${chartGridColor}`"
    />
    <span v-if="!props.data.length" class="no-data-message">
      No data available
    </span>
  </div>
</template>

<style lang="scss" scoped>
.chart-wrapper {
  position: relative;

  .no-data-message {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    color: var(--vt-c-text-2);
    font-style: italic;
  }
}
</style>
