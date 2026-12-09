<script lang="ts" setup>
import { useAppStore } from '@/stores/app';
import { computed } from 'vue';
import Cross from '@/components/icons/CrossIcon.vue';
import CheckCircled from '@/components/icons/CheckCircled.vue';
import InfoCircled from '@/components/icons/InfoCircled.vue';
import { NotificationTypes } from '@/types/application.types';

// Notifications coming in
const appStore = useAppStore();
const notifications = computed(() => appStore.notifications);

function removeNotification(notificationId: number) {
  appStore.removeNotification(notificationId);
}

// Notification Icon
const getNotificationIcon = (type: NotificationTypes) => {
  if (type === 'success') return CheckCircled;
  return InfoCircled;
};
</script>

<template>
  <div class="notification-wrapper">
    <div
      v-for="(notification, notificationKey) of notifications"
      :key="`notification-${notificationKey}`"
      class="notification-card"
      :class="notification.type"
    >
      <component
        :is="getNotificationIcon(notification.type)"
        title=""
        class="notification-card-icon"
      />
      <span class="notification-card-text">
        {{ notification.message }}
      </span>
      <cross
        title="cancel"
        class="notification-card-close-icon"
        @click="removeNotification(notification.id)"
      />
    </div>
  </div>
</template>

<style lang="scss" scoped>
.notification {
  &-wrapper {
    position: absolute;
    bottom: 2rem;
    right: 2rem;
    left: auto;
    display: flex;
    align-items: center;
    flex-direction: column;
    background: transparent;
    z-index: 10;

    @media screen and (max-width: 768px) {
      left: 1rem;
      right: 1rem;
      bottom: 1rem;
      width: auto;
    }
  }

  &-card {
    position: relative;
    width: 38rem;
    max-width: calc(100vw - 2rem);
    background: var(--vt-c-bg-soft);
    border: 1px solid var(--vt-c-divider);
    box-shadow: var(--vt-shadow-3);
    padding: 1.2rem 1.4rem;
    border-radius: 4px;
    display: flex;
    align-items: center;
    backdrop-filter: blur(6px);
    -webkit-backdrop-filter: blur(6px);

    @media screen and (max-width: 768px) {
      width: auto;
    }

    &:not(:last-child) {
      margin-bottom: 2rem;
    }

    &.success {
      background-color: var(--vt-c-success-muted);
      border-color: var(--vt-c-success);
    }

    &.error {
      background-color: var(--vt-c-danger-muted);
      border-color: var(--vt-c-danger);
    }

    &.info {
      background-color: var(--vt-c-info-muted);
      border-color: var(--vt-c-info);
    }

    &.warning {
      background-color: var(--vt-c-warning-muted);
      border-color: var(--vt-c-warning);
    }

    &-text {
      font-size: 1.4rem;
      color: var(--vt-c-text-1);
      flex: 0 0 84%;
      line-height: 2rem;
      margin-right: auto;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    &-close-icon {
      width: 1.4rem;
      height: 1.4rem;

      &:hover {
        cursor: pointer;
      }
    }

    &-icon {
      width: 1.4rem;
      height: 1.4rem;
      margin-right: 1.2rem;
    }
  }
}
</style>
