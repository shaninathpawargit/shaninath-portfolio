<template>
  <section class="section-pad skills-section" id="skills">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Skills</h2>
        <div class="section-rule" />
      </div>

      <div class="skills-grid">
        <div
          class="skill-card card"
          v-for="(cat, i) in store.skills"
          :key="cat.category"
          :style="{ animationDelay: i * 0.08 + 's' }"
        >
          <div class="skill-header">
            <span class="skill-icon">{{ cat.icon }}</span>
            <span class="skill-cat">{{ cat.category }}</span>
          </div>
          <div class="skill-items">
            <span
              class="skill-pill"
              v-for="item in cat.items"
              :key="item"
            >{{ item }}</span>
          </div>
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
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 18px;
}

.skill-card {
  display: flex;
  flex-direction: column;
  gap: 18px;
  animation: fadeUp 0.5s ease both;
  cursor: default;
}
.skill-card:hover { transform: translateY(-5px); }

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

.skill-header {
  display: flex;
  align-items: center;
  gap: 10px;
}

.skill-icon {
  font-size: 1.1rem;
  color: var(--teal);
  width: 28px;
  text-align: center;
}

.skill-cat {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: var(--teal);
}

.skill-items {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.skill-pill {
  padding: 5px 12px;
  background: var(--surface2);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  font-size: 0.65rem;
  color: var(--text-dim);
  transition: var(--transition);
  letter-spacing: 0.04em;
}
.skill-card:hover .skill-pill {
  border-color: rgba(91,138,255,0.25);
  color: var(--text);
}
</style>
