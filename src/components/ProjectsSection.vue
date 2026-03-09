<template>
  <section class="section-pad" id="projects">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Projects</h2>
        <div class="section-rule" />
      </div>

      <!-- Featured row -->
      <div class="featured-grid">
        <div
          class="project-card featured card"
          v-for="(p, i) in store.featuredProjects"
          :key="p.name"
          :style="{ animationDelay: i * 0.1 + 's' }"
        >
          <div class="card-top-bar" />
          <div class="project-meta">
            <span class="project-client tag">{{ p.client }}</span>
            <span class="project-period">{{ p.period }}</span>
          </div>
          <h3 class="project-name">{{ p.name }}</h3>
          <p class="project-desc">{{ p.desc }}</p>
          <div class="project-stack">
            <span class="tag muted" v-for="t in p.stack" :key="t">{{ t }}</span>
          </div>
        </div>
      </div>

      <!-- Other projects -->
      <div class="other-grid">
        <div
          class="project-card card"
          v-for="(p, i) in otherProjects"
          :key="p.name"
          :style="{ animationDelay: (i + 2) * 0.1 + 's' }"
        >
          <div class="card-top-bar" />
          <div class="project-meta">
            <span class="project-client tag">{{ p.client }}</span>
            <span class="project-period">{{ p.period }}</span>
          </div>
          <h3 class="project-name">{{ p.name }}</h3>
          <p class="project-desc">{{ p.desc }}</p>
          <div class="project-stack">
            <span class="tag muted" v-for="t in p.stack" :key="t">{{ t }}</span>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue'
import { usePortfolioStore } from '@/stores/portfolio'

const store = usePortfolioStore()
const otherProjects = computed(() => store.projects.filter(p => !p.featured))
</script>

<style scoped>
.featured-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(360px, 1fr));
  gap: 22px;
  margin-bottom: 22px;
}
.other-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 18px;
}

.project-card {
  display: flex;
  flex-direction: column;
  gap: 14px;
  position: relative;
  overflow: hidden;
  cursor: default;
  animation: fadeUp 0.5s ease both;
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(18px); }
  to   { opacity: 1; transform: translateY(0); }
}

.card-top-bar {
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--accent), var(--teal));
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}
.project-card:hover .card-top-bar { transform: scaleX(1); }
.project-card:hover { transform: translateY(-5px); }

.project-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.project-period {
  font-size: 0.6rem;
  color: var(--muted);
  letter-spacing: 0.08em;
  white-space: nowrap;
}

.project-name {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.15rem;
  letter-spacing: -0.01em;
  line-height: 1.2;
}

.featured .project-name { font-size: 1.3rem; }

.project-desc {
  font-size: 0.72rem;
  line-height: 1.85;
  color: var(--text-dim);
  flex: 1;
}

.project-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  padding-top: 6px;
  border-top: 1px solid var(--border);
}
</style>
