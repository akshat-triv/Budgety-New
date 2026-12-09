<script setup lang="ts">
import { computed } from 'vue';

import FoodIcon from './icons/FoodIcon.vue';
import ShopCartIcon from './icons/ShopCartIcon.vue';
import HouseIcon from './icons/HouseIcon.vue';
import WineIcon from './icons/WineIcon.vue';
import WalletIcon from './icons/WalletIcon.vue';
import TaxiIcon from './icons/TaxiIcon.vue';
import MedicalIcon from './icons/MedicalIcon.vue';
import ClothingIcon from './icons/ClothingIcon.vue';
import CreditCardIcon from './icons/CreditCardIcon.vue';
import DevicesIcon from './icons/DevicesIcon.vue';

import DeleteIcon from './icons/DeleteIcon.vue';
import DogPawIcon from './icons/DogPawIcon.vue';
import FlightIcon from './icons/FlightIcon.vue';
import GamingControllerIcon from './icons/GamingControllerIcon.vue';
import GiftIcon from './icons/GiftIcon.vue';
import GroupsIcon from './icons/GroupsIcon.vue';
import PersonalCareIcon from './icons/PersonalCareIcon.vue';
import SupportAgentIcon from './icons/SupportAgentIcon.vue';
import UtilitiesIcon from './icons/UtilitiesIcon.vue';

export type Transaction = {
  type: 'Credited' | 'Debited';
  description: string;
  amount: number | null;
  tag: string;
  date: string;
};

const props = defineProps<Transaction>();
const emit = defineEmits(['delete']);

const TransactionIcon = computed(() => {
  if (props.tag === 'Food') return FoodIcon;
  if (props.tag === 'Housing') return HouseIcon;
  if (props.tag === 'Drinks & Ciggs') return WineIcon;
  if (
    props.tag === 'Money' ||
    props.tag === 'Savings' ||
    props.tag === 'Investments'
  )
    return WalletIcon;
  if (props.tag === 'Transportation') return TaxiIcon;
  if (props.tag === 'Health Care' || props.tag === 'Insurance')
    return MedicalIcon;
  if (props.tag === 'Miscellaneous') return ShopCartIcon;
  if (props.tag === 'Clothing') return ClothingIcon;
  if (props.tag === 'Technology') return DevicesIcon;
  if (props.tag === 'Utilities') return UtilitiesIcon;
  if (props.tag === 'Debt Payments') return CreditCardIcon;
  if (props.tag === 'Personal Care') return PersonalCareIcon;
  if (props.tag === 'Entertainment') return GamingControllerIcon;
  if (props.tag === 'Child and Dependent Care') return GroupsIcon;
  if (props.tag === 'Gifts and Donations') return GiftIcon;
  if (props.tag === 'Travel') return FlightIcon;
  if (props.tag === 'Professional Services') return SupportAgentIcon;
  if (props.tag === 'Pet Care') return DogPawIcon;
  return null;
});

const formattedAmount = computed(() => {
  if (!props.amount) return 'N/A';
  return new Intl.NumberFormat('en-IN', {
    style: 'currency',
    currency: 'INR',
  }).format(props.amount);
});

const formattedDate = computed(() => {
  return new Date(props.date).toDateString();
});
</script>

<template>
  <div class="transaction-card">
    <div class="transaction-card-main">
      <div class="transaction-card-icon-wrapper">
        <template v-if="TransactionIcon">
          <component
            :is="TransactionIcon"
            :title="props.tag"
            class="transaction-card-icon"
          />
        </template>
      </div>
      <div class="transaction-card-text-wrapper">
        <h3>{{ props.description }}</h3>
        <span>{{ props.tag }}</span>
      </div>
    </div>
    <div class="transaction-card-date transaction-card-text-wrapper">
      <span>{{ formattedDate }}</span>
    </div>
    <div class="transaction-card-meta">
      <div class="transaction-card-amount transaction-card-text-wrapper">
        <h4>{{ formattedAmount }}</h4>
      </div>
      <div
        class="transaction-card-type"
        :class="{
          debited: props.type === 'Debited',
          credited: props.type === 'Credited',
        }"
      >
        <span>{{ props.type }}</span>
      </div>
    </div>
    <div class="transaction-card-delete">
      <div
        class="transaction-card-icon-wrapper secondary"
        @click="emit('delete')"
      >
        <delete-icon class="transaction-card-icon" />
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.transaction-card {
  width: 100%;
  padding: 2rem 2.4rem;
  border-radius: 0.8rem;
  background-color: var(--vt-c-bg-soft);
  border: 1px solid var(--vt-c-divider);
  display: grid;
  grid-template-columns: minmax(0, 1fr) 16rem 14rem 12rem 4.8rem;
  column-gap: 2rem;
  align-items: center;
  box-shadow: var(--vt-shadow-2);

  &-main {
    display: flex;
    align-items: center;
    min-width: 0;

    .transaction-card-icon-wrapper {
      flex-shrink: 0;
      margin-right: 2rem;
    }

    .transaction-card-text-wrapper {
      flex: 1;
      min-width: 0;
    }
  }

  &-meta {
    display: contents;
  }

  &-date {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  &-amount {
    text-align: right;
    white-space: nowrap;

    h4 {
      overflow: hidden;
      text-overflow: ellipsis;
    }
  }

  &-delete {
    display: flex;
    align-items: center;
    justify-content: flex-end;
  }

  &-type {
    color: var(--vt-c-brand-contrast);
    padding: 1.2rem 1.6rem;
    border-radius: 5rem;
    width: 12rem;
    box-sizing: border-box;
    text-align: center;
    justify-self: stretch;
    display: flex;
    align-items: center;
    justify-content: center;
    white-space: nowrap;

    &.credited {
      background: var(--vt-c-success);
      color: var(--vt-c-bg);
    }

    &.debited {
      background: var(--vt-c-danger);
      color: var(--vt-c-bg);
    }
  }

  &-icon {
    width: 100%;
    height: 100%;

    &-wrapper {
      background: var(--vt-c-bg-mute);
      display: flex;
      justify-content: center;
      align-items: center;
      color: var(--vt-c-text-1);

      width: 4.8rem;
      height: 4.8rem;
      padding: 1.2rem;

      &.secondary {
        background: none;
        padding: 1.2rem;

        .transaction-card-icon {
          color: var(--vt-c-text-3);
          &:hover {
            cursor: pointer;
          }
        }
      }
    }
  }

  &-text-wrapper {
    h3,
    h4 {
      color: var(--vt-c-text-1);
    }

    h3 {
      font-size: 1.8rem;
      width: 100%;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    h4 {
      font-size: 1.6rem;
    }

    span {
      display: block;
      color: var(--vt-c-text-2);
      font-size: 1.4rem;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
  }
}

@media screen and (max-width: 768px) {
  .transaction-card {
    display: grid;
    grid-template-columns: 1fr auto;
    grid-template-areas:
      'main date'
      'meta delete';
    align-items: center;
    column-gap: 1.2rem;
    row-gap: 1.2rem;
    padding: 1.6rem;

    &-main {
      grid-area: main;
      min-width: 0;

      .transaction-card-icon-wrapper {
        margin-right: 1.2rem;
        flex-shrink: 0;
      }

      .transaction-card-text-wrapper {
        min-width: 0;

        h3 {
          max-width: none;
          width: auto;
        }
      }
    }

    &-date {
      grid-area: date;
      align-self: start;
      text-align: right;
      white-space: nowrap;

      span {
        font-size: 1.2rem;
      }
    }

    &-meta {
      grid-area: meta;
      display: flex;
      align-items: center;
      gap: 1.2rem;
      flex-wrap: wrap;
      min-width: 0;
    }

    &-type {
      padding: 0.6rem 1rem;
      font-size: 1.2rem;
      width: fit-content;
    }

    &-delete {
      grid-area: delete;
      justify-self: end;
      align-self: center;
    }
  }
}
</style>
