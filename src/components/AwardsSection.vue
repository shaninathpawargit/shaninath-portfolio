<template>
  <section class="section-pad awards-section" id="awards">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Awards</h2>
        <div class="section-rule" />
      </div>

      <div class="awards-grid">
        <div
          class="award-card card"
          v-for="(award, i) in store.awards"
          :key="award.name"
          :style="{ animationDelay: i * 0.09 + 's' }"
        >
          <div class="award-icon">{{ award.icon }}</div>
          <div class="award-year tag">{{ award.year }}</div>
          <div class="award-name">{{ award.name }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { usePortfolioStore } from '@/stores/portfolio'
const store = usePortfolioStore()
</script>

<style scoped>
.awards-section {
  background: var(--bg2);
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
}

.awards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(190px, 1fr));
  gap: 18px;
}

.award-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 12px;
  padding: 32px 20px;
  cursor: default;
  animation: fadeUp 0.5s ease both;
}
.award-card:hover { transform: translateY(-5px); border-color: var(--accent); }

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}

.award-icon {
  font-size: 2.2rem;
  filter: grayscale(0.2);
}
.award-year { font-size: 0.58rem; }
.award-name {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 0.82rem;
  line-height: 1.4;
  color: var(--text);
}
</style>
