<script lang="ts" setup>
import TransactionCard from '@/components/TransactionCard.vue';
import PieChart from '@/components/PieChart.vue';
import GlobalHeader from '@/components/GlobalHeader.vue';
import BarGraph from '@/components/BarGraph.vue';
import AddNewTransaction from '@/components/AddNewTransaction.vue';
import AddNewTransactionModal from '@/components/AddNewTransactionModal.vue';
import AlertConfirmModal from '@/components/AlertConfirmModal.vue';
import UpdateUserDetails from '@/components/UpdateUserDetails.vue';
import CommonButton from '@/components/CommonButton.vue';

import { reactive, computed, ref, watch } from 'vue';

import type { Transaction } from '@/types/transaction.types';
import { useTransactionStore } from '@/stores/transactions';
import CommonChartWrapper from '@/components/CommonChartWrapper.vue';

import {
  getAllTransactions,
  deleteTransactionFromDB,
} from '@/transactionsController';

import { useInfiniteScroll } from '@vueuse/core';
import { useUserStore } from '@/stores/user';
import router from '@/router';
import { useAppStore } from '@/stores/app';

const transactionStore = useTransactionStore();
const appStore = useAppStore();
const userStore = useUserStore();

const transactions = computed(() => transactionStore.visibleTransactions);
const user = computed(() => userStore.user);

const confirm = ref<InstanceType<typeof AlertConfirmModal> | null>(null);

const updateUserDetailsModalActive = ref(false);
const addTransactionModalActive = ref(false);

async function deleteTransaction(transactionId: string) {
  const res = await confirm.value?.openModal(
    'You sure want to delete the transaction?',
    false
  );

  if (!res) return;

  const response = await deleteTransactionFromDB(transactionId);

  appStore.addNotification(response.message, response.type);

  if (response.type !== 'success') return;

  transactionStore.deleteTransaction(transactionId);
}

// ---------------- Expense ratio chart data ------------

const expenseRatioPreset = ref<'Last 7 days' | 'This month' | 'Custom date'>(
  'Last 7 days'
);

const expenseRatioDates = reactive({ toDate: '', fromDate: '' });

watch(
  expenseRatioPreset,
  (newValue) => {
    if (newValue !== 'Custom date')
      expenseRatioDates.toDate = new Date().toISOString().split('T')[0];

    if (newValue === 'Last 7 days')
      expenseRatioDates.fromDate = new Date(
        new Date().setDate(new Date().getDate() - 7)
      )
        .toISOString()
        .split('T')[0];

    if (newValue === 'This month')
      expenseRatioDates.fromDate = new Date(
        new Date().setDate(new Date().getDate() - (new Date().getDate() - 1))
      )
        .toISOString()
        .split('T')[0];
  },
  { immediate: true }
);

const pieChartData = computed(() => {
  const transactions = transactionStore.getTransactions(
    expenseRatioDates.fromDate,
    expenseRatioDates.toDate
  );

  const labelsAndData = new Map<string, number>();
  const data = [] as Array<number>;
  const labels = [] as Array<string>;

  for (const transaction of transactions) {
    if (labelsAndData.has(transaction.tag) && transaction.type === 'Debited') {
      let groupAmount = Number(labelsAndData.get(transaction.tag));
      labelsAndData.set(transaction.tag, groupAmount + transaction.amount);
    } else if (transaction.type === 'Debited')
      labelsAndData.set(transaction.tag, transaction.amount);
  }

  for (const [label, amount] of labelsAndData.entries()) {
    labels.push(label);
    data.push(amount);
  }

  return { labels, data };
});

// ----------------- Expenses bar graph ----------------

const expensesPreset = ref<'In Months' | 'In Years'>('In Months');

const expensesDates = reactive({ toDate: '', fromDate: '' });

expensesDates.toDate = new Date().toISOString().split('T')[0];
expensesDates.fromDate = `${new Date().getFullYear()}-01-01`;

const barGraphData = computed(() => {
  const transactions = transactionStore.getTransactions(
    expensesDates.fromDate,
    expensesDates.toDate
  );

  if (!transactions.length) return { labels: [], data: [] };

  const debitData = new Map<string, number>();
  const creditData = new Map<string, number>();
  const savingsData = new Map<string, number>();
  const investmentsData = new Map<string, number>();

  for (const transaction of transactions) {
    const month = new Date(transaction.date).toDateString().split(' ')[1];

    if (!debitData.has(month)) {
      debitData.set(month, 0);
    }
    if (!creditData.has(month)) {
      creditData.set(month, 0);
    }
    if (!savingsData.has(month)) {
      savingsData.set(month, 0);
    }
    if (!investmentsData.has(month)) {
      investmentsData.set(month, 0);
    }

    if (transaction.type === 'Debited') {
      if (transaction.tag === 'Savings') {
        const groupAmount = Number(savingsData.get(month));
        savingsData.set(month, groupAmount + transaction.amount);

        continue;
      } else if (transaction.tag === 'Investments') {
        const groupAmount = Number(investmentsData.get(month));
        investmentsData.set(month, groupAmount + transaction.amount);

        continue;
      }

      const groupAmount = Number(debitData.get(month));
      debitData.set(month, groupAmount + transaction.amount);
    } else if (transaction.type === 'Credited') {
      const groupAmount = Number(creditData.get(month));
      creditData.set(month, groupAmount + transaction.amount);
    }
  }

  return {
    labels: Array.from(debitData.keys()),
    data: [
      Array.from(debitData.values()),
      Array.from(creditData.values()),
      Array.from(savingsData.values()),
      Array.from(investmentsData.values()),
    ],
  };
});

// Load from local storage
const transactionLoading = ref(false);

async function loadFromSupabese() {
  transactionLoading.value = true;
  const transactions = await getAllTransactions();
  transactionLoading.value = false;
  transactionStore.addTransactions(
    transactions as unknown as Array<Transaction>,
    true
  );

  appStore.addNotification('Transactions loaded successfully.', 'info');
}

const transactionsWrapper = ref<HTMLElement | null>(null);

useInfiniteScroll(
  transactionsWrapper,
  () => {
    transactionStore.showMoreTransactions();
  },
  { distance: 10 }
);

watch(
  user,
  async (newUser) => {
    if (newUser !== null) {
      await loadFromSupabese();
    }
  },
  { immediate: true }
);

async function signoutUser() {
  await userStore.signoutUser();
  router.push({ name: 'signin' });
}
</script>

<template>
  <div v-if="user !== null" class="dashboard-view">
    <global-header
      :current-balance="user.current"
      :savings-balance="user.savings"
      :investments-balance="user.investments"
      :user-name="user.name"
      :user-email="user.email"
      @logout="signoutUser"
      @update-profile="updateUserDetailsModalActive = true"
    />
    <div class="dashboard-view-body">
      <div class="add-transaction-cta">
        <common-button
          :button-text="'Add Transaction'"
          @click="addTransactionModalActive = true"
        />
      </div>
      <div class="transactions-view">
        <add-new-transaction class="add-new-transaction-inline" />
        <div class="transaction-divider">
          <span class="text">Transactions</span>
        </div>
        <div ref="transactionsWrapper" class="transactions-wrapper">
          <TransactionCard
            v-for="(transactionDetail, transactionIdx) of transactions"
            :key="`transaction-${transactionIdx}`"
            :type="transactionDetail.type"
            :description="transactionDetail.description"
            :date="transactionDetail.date"
            :amount="transactionDetail.amount"
            :tag="transactionDetail.tag"
            @delete="deleteTransaction(transactionDetail.transaction_id)"
          />
          <div v-if="transactionLoading" class="spinner-wrapper">
            <span class="spinner"></span>
          </div>
        </div>
      </div>
      <div class="analytics-view">
        <common-chart-wrapper
          :title="'Expense Ratio'"
          :date-preset-value="expenseRatioPreset"
          :to-date="expenseRatioDates.toDate"
          :from-date="expenseRatioDates.fromDate"
          :date-preset-options="['Last 7 days', 'This month', 'Custom date']"
          :readonly="expenseRatioPreset !== 'Custom date'"
          @update:date-preset-value="expenseRatioPreset = $event"
          @update:from-date="expenseRatioDates.fromDate = $event"
          @update:to-date="expenseRatioDates.toDate = $event"
        >
          <pie-chart
            :data-label="'Expense Distribution'"
            :data="pieChartData.data"
            :labels="pieChartData.labels"
          />
        </common-chart-wrapper>
        <common-chart-wrapper
          :title="'Expenses'"
          :date-preset-value="expensesPreset"
          :to-date="expensesDates.toDate"
          :from-date="expensesDates.fromDate"
          :date-preset-options="['In Months', 'In Years']"
          :readonly="false"
          @update:date-preset-value="expensesPreset = $event"
          @update:from-date="expensesDates.fromDate = $event"
          @update:to-date="expensesDates.toDate = $event"
        >
          <bar-graph
            :data-label="['Expenses', 'Income', 'Savings', 'Investments']"
            :data="barGraphData.data"
            :labels="barGraphData.labels"
          />
        </common-chart-wrapper>
      </div>
    </div>
  </div>
  <div v-else class="spinner-wrapper">
    <span class="spinner"></span>
  </div>
  <teleport to="#app">
    <alert-confirm-modal ref="confirm" />
  </teleport>
  <teleport to="#app">
    <update-user-details
      :modal-active="updateUserDetailsModalActive"
      @close-modal="updateUserDetailsModalActive = false"
    />
  </teleport>
  <teleport to="#app">
    <add-new-transaction-modal
      :modal-active="addTransactionModalActive"
      @close-modal="addTransactionModalActive = false"
    />
  </teleport>
</template>

<style lang="scss" scoped>
.dashboard-view {
  width: 100%;
  height: 100%;
  overflow: hidden;
  display: flex;
  flex-direction: column;

  &-body {
    display: flex;
    justify-content: space-between;
    flex: 1;
    overflow: hidden;
  }
}

.add-transaction-cta {
  display: none;
}

.transactions-wrapper {
  display: flex;
  flex-direction: column;
  padding: 1rem 2rem;
  overflow-y: auto;
  flex: 1;
  position: relative;

  & > * {
    &:not(:last-of-type) {
      margin-bottom: 2rem;
    }
  }
}

.analytics-view {
  display: flex;
  flex-direction: column;
  padding: 1rem;
  overflow-y: auto;
  flex: 1;

  & > * {
    &:not(:last-of-type) {
      margin-bottom: 2rem;
    }
  }
}
.transaction-divider {
  height: 1px;
  background-color: var(--vt-c-divider);
  width: 100%;
  position: relative;
  margin: 3.2rem 0 2.2rem;

  .text {
    display: block;
    position: absolute;
    font-size: 1.4rem;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: var(--vt-c-bg);
    color: var(--vt-c-text-2);
    padding: 0.4rem 1.2rem;
  }
}

.transactions-view {
  display: flex;
  flex-direction: column;
  width: calc(75% - 1rem);
  margin-right: 1rem;
}

@media screen and (max-width: 768px) {
  .dashboard-view {
    overflow: hidden;

    &-body {
      flex-direction: column;
      overflow-y: auto;
      padding: 0 1.2rem 2rem;
      gap: 1.6rem;
    }
  }

  .add-transaction-cta {
    display: block;
    order: 1;
    width: 100%;

    :deep(.common-button) {
      width: 100%;
    }
  }

  .analytics-view {
    order: 2;
    width: 100%;
    padding: 0;
    overflow: visible;
    flex: none;
  }

  .transactions-view {
    order: 3;
    width: 100%;
    margin-right: 0;
    flex: none;
    min-height: 40rem;

    .add-new-transaction-inline {
      display: none;
    }

    .transaction-divider {
      margin-top: 0.8rem;
    }
  }

  .transactions-wrapper {
    max-height: 48rem;
    padding: 1rem 0;
    flex: none;
  }
}
</style>
