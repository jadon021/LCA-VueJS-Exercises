<script>
export default {
  name: "CartPanel",
  props: {
    items: { type: Array, required: true },
    subtotal: { type: Number, required: true },
    discountAmount: { type: Number, required: true },
    taxAmount: { type: Number, required: true },
    grandTotal: { type: Number, required: true },
    couponCode: { type: String, required: true },
    couponMessage: { type: String, default: "" },
    couponValid: { type: Boolean, default: false },
  },
  emits: ["update-qty", "remove-item", "clear-cart", "apply-coupon"],
  data() {
    return {
      draftCode: this.couponCode,
    };
  },
  watch: {
    couponCode(newVal) {
      this.draftCode = newVal;
    },
  },
  methods: {
    submitCoupon() {
      this.$emit("apply-coupon", this.draftCode);
    },
  },
};
</script>

<template>
  <aside class="cart-panel">
    <div class="cart-header">
      <h2>Your Cart</h2>
      <button
        v-if="items.length"
        type="button"
        class="btn-clear"
        @click="$emit('clear-cart')"
      >
        Clear Cart
      </button>
    </div>

    <div v-if="!items.length" class="empty-cart">
      <p>Your cart is empty.</p>
      <span
        >Select a cooking class from the catalogue to start your booking.</span
      >
    </div>

    <template v-else>
      <TransitionGroup name="cart-item" tag="ul" class="cart-list">
        <li v-for="item in items" :key="item.id" class="cart-row">
          <div class="cart-info">
            <h3>{{ item.title }}</h3>
            <p>R{{ item.price.toLocaleString() }} each</p>
            <p class="line-total">
              Line total:
              <strong>R{{ (item.price * item.qty).toLocaleString() }}</strong>
            </p>
          </div>

          <div class="cart-actions">
            <div class="qty-box">
              <button
                type="button"
                aria-label="Decrease quantity"
                @click="$emit('update-qty', item.id, item.qty - 1)"
              >
                -
              </button>
              <span>{{ item.qty }}</span>
              <button
                type="button"
                aria-label="Increase quantity"
                @click="$emit('update-qty', item.id, item.qty + 1)"
              >
                +
              </button>
            </div>
            <button
              type="button"
              class="btn-remove"
              @click="$emit('remove-item', item.id)"
            >
              Remove
            </button>
          </div>
        </li>
      </TransitionGroup>

      <form class="coupon-box" @submit.prevent="submitCoupon">
        <input
          v-model="draftCode"
          type="text"
          placeholder="Coupon code (try SAVE10)"
          aria-label="Coupon code"
        />
        <button type="submit">Apply</button>
      </form>
      <p
        v-if="couponMessage"
        class="coupon-msg"
        :class="couponValid ? 'ok' : 'err'"
      >
        {{ couponMessage }}
      </p>

      <div class="summary">
        <div class="summary-row">
          <span>Subtotal</span>
          <span>R{{ subtotal.toFixed(2) }}</span>
        </div>
        <div v-if="discountAmount > 0" class="summary-row discount">
          <span>Discount (SAVE10)</span>
          <span>-R{{ discountAmount.toFixed(2) }}</span>
        </div>
        <div class="summary-row">
          <span>Tax (15% VAT)</span>
          <span>R{{ taxAmount.toFixed(2) }}</span>
        </div>
        <div class="summary-row grand">
          <span>Grand Total</span>
          <span>R{{ grandTotal.toFixed(2) }}</span>
        </div>
      </div>

      <button type="button" class="btn-checkout">Simulate Checkout</button>
    </template>
  </aside>
</template>
