<template>
  <div class="menu-item">
    <div class="item-content">
      <h3 class="item-name">{{ item.name }}</h3>
      <div class="item-footer">
        <span
          v-if="item.price"
          class="item-price"
        >
          ${{ item.price.toFixed(2) }}
        </span>
        <span v-else class="item-price no-price">
          Call for price
        </span>
        <q-btn
          flat
          dense
          size="sm"
          icon="add_shopping_cart"
          color="primary"
          @click="$emit('add-to-cart')"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  item: {
    type: Object,
    required: true,
  },
})

defineEmits(['add-to-cart'])
</script>

<style scoped lang="scss">
.menu-item {
  background: white;
  border-radius: 8px;
  overflow: hidden;
  transition: all 0.3s ease;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);

  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 16px rgba(243, 156, 18, 0.15);
  }

  .item-content {
    padding: 1rem;
  }

  .item-name {
    font-size: 1rem;
    font-weight: 600;
    margin: 0 0 0.75rem 0;
    color: #2c3e50;
  }

  .item-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .item-price {
    font-weight: 700;
    color: #f39c12;
    font-size: 1.1rem;

    &.no-price {
      font-size: 0.85rem;
      color: #999;
      font-weight: 500;
    }
  }
}
</style>
