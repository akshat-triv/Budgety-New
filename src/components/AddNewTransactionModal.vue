<script setup lang="ts">
import { onMounted, onUnmounted, ref, toRefs, watch } from 'vue';
import CommonButton from './CommonButton.vue';
import AddNewTransaction from './AddNewTransaction.vue';

const props = defineProps<{
  modalActive: boolean;
}>();

const { modalActive } = toRefs(props);

watch(
  modalActive,
  (newValue) => {
    if (newValue) showModal.value = newValue;
  },
  { immediate: true }
);

const emit = defineEmits<{
  (e: 'close-modal'): void;
}>();

const showModal = ref(false);

function closeModal() {
  showModal.value = false;
  setTimeout(() => {
    emit('close-modal');
  }, 300);
}

async function onPressEscape(e: KeyboardEvent) {
  if (e.code === 'Escape') {
    e.preventDefault();
    closeModal();
    return;
  }
}

onMounted(async () => {
  window.addEventListener('keydown', onPressEscape);
});

onUnmounted(async () => {
  window.removeEventListener('keydown', onPressEscape);
});
</script>

<template>
  <div
    class="add-new-transaction-modal-wrapper"
    :class="{ active: props.modalActive }"
  >
    <transition name="fade" appear>
      <div
        v-if="showModal"
        class="add-new-transaction-modal-background"
        @click="closeModal"
      ></div>
    </transition>
    <transition name="fade-scale">
      <div v-if="showModal" class="add-new-transaction-modal-box">
        <h2>Add Transaction</h2>
        <AddNewTransaction stacked />
        <div class="add-new-transaction-modal-actions">
          <common-button :buttonText="'Close'" @click="closeModal" />
        </div>
      </div>
    </transition>
  </div>
</template>

<style lang="scss" scoped>
h2 {
  margin-bottom: 1.2rem;
  font-weight: 600;
  color: var(--vt-c-text-1);
}

.add-new-transaction-modal {
  &-wrapper {
    width: 100%;
    height: 100%;
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    z-index: -10;
    display: flex;
    align-items: center;
    justify-content: center;

    &.active {
      z-index: 10;
    }
  }

  &-background {
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.6);
    position: absolute;
    top: 0;
    left: 0;
    z-index: -1;
  }

  &-box {
    width: 48rem;
    max-width: calc(100vw - 2rem);
    max-height: calc(100vh - 2rem);
    overflow-y: auto;
    z-index: 10;
    background-color: var(--vt-c-bg-soft);
    border: 1px solid var(--vt-c-divider);
    border-radius: 8px;
    box-shadow: var(--vt-shadow-4);
    padding: 1.2rem 2rem;
  }

  &-actions {
    display: flex;
    justify-content: flex-end;
    margin-top: 1.6rem;
  }
}
</style>
