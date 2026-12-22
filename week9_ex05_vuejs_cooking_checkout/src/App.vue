<
<script>
import { courses } from "./data/courses.js";
import CourseCatalogue from "./components/CourseCatalogue.vue";
import CartPanel from "./components/CartPanel.vue";

const CART_KEY = "cooking_masterclass_cart";
const TAX_RATE = 0.15;

export default {
  name: "App",
  components: {
    CourseCatalogue,
    CartPanel,
  },
  data() {
    return {
      courses,
      cart: [],
      couponCode: "",
      couponValid: false,
      couponMessage: "",
    };
  },
  created() {
    const saved = localStorage.getItem(CART_KEY);
    if (saved) {
      try {
        const parsed = JSON.parse(saved);
        if (Array.isArray(parsed)) {
          this.cart = parsed;
        }
      } catch {
        this.cart = [];
      }
    }
  },
  computed: {
    totalCartCount() {
      return this.cart.reduce((sum, item) => sum + item.qty, 0);
    },
    subtotal() {
      return this.cart.reduce((sum, item) => sum + item.price * item.qty, 0);
    },
    discountAmount() {
      return this.couponValid ? this.subtotal * 0.1 : 0;
    },
    taxableAmount() {
      return Math.max(0, this.subtotal - this.discountAmount);
    },
    taxAmount() {
      return this.taxableAmount * TAX_RATE;
    },
    grandTotal() {
      return this.taxableAmount + this.taxAmount;
    },
  },
  methods: {
    persistCart() {
      localStorage.setItem(CART_KEY, JSON.stringify(this.cart));
    },
    addToCart(course) {
      if (course.soldOut) return;
      const existing = this.cart.find((item) => item.id === course.id);
      if (existing) {
        existing.qty += 1;
      } else {
        this.cart.push({
          id: course.id,
          title: course.title,
          price: course.price,
          qty: 1,
        });
      }
      this.persistCart();
    },
    updateQty(courseId, nextQty) {
      if (nextQty <= 0) {
        this.removeItem(courseId);
        return;
      }
      const target = this.cart.find((item) => item.id === courseId);
      if (target) {
        target.qty = nextQty;
        this.persistCart();
      }
    },
    removeItem(courseId) {
      this.cart = this.cart.filter((item) => item.id !== courseId);
      this.persistCart();
    },
    clearCart() {
      this.cart = [];
      this.couponCode = "";
      this.couponValid = false;
      this.couponMessage = "";
      this.persistCart();
    },
    applyCoupon(rawCode) {
      const normalized = (rawCode || "").trim().toUpperCase();
      this.couponCode = normalized;
      if (!normalized) {
        this.couponValid = false;
        this.couponMessage = "Enter a coupon code to apply.";
        return;
      }
      if (normalized === "SAVE10") {
        this.couponValid = true;
        this.couponMessage = "SAVE10 applied: 10% off subtotal.";
      } else {
        this.couponValid = false;
        this.couponMessage = "Invalid code. Try SAVE10.";
      }
    },
  },
};
</script>

<template>
  <div class="page">
    <header class="topbar">
      <div class="topbar-inner">
        <div>
          <h1>Cooking Masterclass</h1>
          <p>Culinary Course Checkout Prototype</p>
        </div>
        <span class="cart-pill"
          >Cart Items: <strong>{{ totalCartCount }}</strong></span
        >
      </div>
    </header>

    <main class="checkout-layout">
      <CourseCatalogue :courses="courses" @add-to-cart="addToCart" />

      <CartPanel
        :items="cart"
        :subtotal="subtotal"
        :discount-amount="discountAmount"
        :tax-amount="taxAmount"
        :grand-total="grandTotal"
        :coupon-code="couponCode"
        :coupon-message="couponMessage"
        :coupon-valid="couponValid"
        @update-qty="updateQty"
        @remove-item="removeItem"
        @clear-cart="clearCart"
        @apply-coupon="applyCoupon"
      />
    </main>
  </div>
</template>
