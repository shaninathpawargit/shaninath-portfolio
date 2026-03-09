<template>
  <section class="section-pad timeline-section" id="experience">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Timeline</h2>
        <div class="section-rule" />
      </div>

      <!-- Tab switcher -->
      <div class="tabs">
        <button
          class="tab-btn"
          :class="{ active: store.activeTimelineTab === 'experience' }"
          @click="store.setTimelineTab('experience')"
        >
          <span class="tab-icon">◈</span> Experience
        </button>
        <button
          class="tab-btn"
          :class="{ active: store.activeTimelineTab === 'education' }"
          @click="store.setTimelineTab('education')"
        >
          <span class="tab-icon">◎</span> Education
        </button>
      </div>

      <!-- Experience Timeline -->
      <Transition name="fade" mode="out-in">
        <div class="timeline" v-if="store.activeTimelineTab === 'experience'" key="exp">
          <div
            class="tl-item"
            v-for="(item, i) in store.experience"
            :key="item.role + i"
            :style="{ animationDelay: i * 0.12 + 's' }"
          >
            <div class="tl-spine">
              <div class="tl-dot" :class="{ current: item.current }" />
              <div class="tl-line" v-if="i < store.experience.length - 1" />
            </div>
            <div class="tl-body">
              <div class="tl-period">{{ item.period }}</div>
              <div class="tl-card card">
                <div class="tl-card-top">
                  <div>
                    <div class="tl-role">{{ item.role }}</div>
                    <div class="tl-company">
                      {{ item.company }}
                      <span class="tl-client">· {{ item.client }}</span>
                    </div>
                  </div>
                  <span v-if="item.current" class="current-badge tag teal">Current</span>
                </div>
                <ul class="tl-highlights">
                  <li v-for="h in item.highlights" :key="h">
                    <span class="tl-bullet">▸</span>
                    {{ h }}
                  </li>
                </ul>
                <div class="tl-chips">
                  <span class="tag muted" v-for="t in item.tech" :key="t">{{ t }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Education Timeline -->
        <div class="timeline" v-else key="edu">
          <div
            class="tl-item"
            v-for="(item, i) in store.education"
            :key="item.degree + i"
            :style="{ animationDelay: i * 0.12 + 's' }"
          >
            <div class="tl-spine">
              <div class="tl-dot edu" />
            </div>
            <div class="tl-body">
              <div class="tl-period edu-period">{{ item.period }}</div>
              <div class="tl-card card">
                <div class="tl-role">{{ item.degree }}</div>
                <div class="tl-company">{{ item.institution }}</div>
                <div class="edu-meta">
                  <span class="edu-meta-item">
                    <span class="edu-icon">◎</span> {{ item.location }}
                  </span>
                  <span class="edu-meta-item">
                    <span class="edu-icon">★</span> GPA: {{ item.gpa }}
                  </span>
                </div>
                <p class="tl-detail">{{ item.detail }}</p>
              </div>
            </div>
          </div>
        </div>
      </Transition>
    </div>
  </section>
</template>

<script setup>
import { usePortfolioStore } from '@/stores/portfolio'
const store = usePortfolioStore()
</script>

<style scoped>
.timeline-section {
  background: var(--bg2);
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
}

/* Tabs */
.tabs {
  display: flex;
  gap: 4px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 5px;
  width: fit-content;
  margin-bottom: 52px;
}

.tab-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 24px;
  border-radius: var(--radius-sm);
  font-family: var(--font-mono);
  font-size: 0.68rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--muted);
  transition: var(--transition);
}
.tab-btn:hover { color: var(--text); }
.tab-btn.active {
  background: var(--accent);
  color: #fff;
}
.tab-icon { font-size: 0.7rem; }

/* Timeline layout */
.timeline { display: flex; flex-direction: column; gap: 0; }

.tl-item {
  display: flex;
  gap: 24px;
  animation: fadeUp 0.5s ease both;
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}

.tl-spine {
  display: flex;
  flex-direction: column;
  align-items: center;
  flex-shrink: 0;
  padding-top: 24px;
}

.tl-dot {
  width: 14px; height: 14px;
  border-radius: 50%;
  background: var(--accent);
  border: 2px solid var(--bg);
  box-shadow: 0 0 12px rgba(91,138,255,0.5);
  flex-shrink: 0;
  transition: var(--transition);
}
.tl-dot.current {
  background: var(--teal);
  box-shadow: 0 0 16px rgba(45,226,197,0.6);
  animation: dotPulse 2.5s infinite;
}
.tl-dot.edu { background: var(--teal); box-shadow: 0 0 12px rgba(45,226,197,0.5); }

@keyframes dotPulse {
  0%,100% { transform: scale(1); }
  50%      { transform: scale(1.2); }
}

.tl-line {
  flex: 1;
  width: 1px;
  min-height: 32px;
  background: linear-gradient(to bottom, var(--border-strong), transparent);
  margin: 6px 0;
}

.tl-body {
  flex: 1;
  padding-bottom: 36px;
}

.tl-period {
  font-size: 0.62rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--accent);
  margin-bottom: 10px;
  margin-top: 20px;
}
.edu-period { color: var(--teal); }

.tl-card { cursor: default; }
.tl-card:hover { border-color: var(--border-strong); }

.tl-card-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 16px;
}

.tl-role {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.1rem;
  margin-bottom: 4px;
  line-height: 1.2;
}
.tl-company {
  font-size: 0.7rem;
  color: var(--teal);
  letter-spacing: 0.04em;
}
.tl-client { color: var(--muted); }

.current-badge { white-space: nowrap; flex-shrink: 0; }

.tl-highlights {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 18px;
}
.tl-highlights li {
  display: flex;
  gap: 10px;
  font-size: 0.73rem;
  line-height: 1.75;
  color: var(--text-dim);
}
.tl-bullet {
  color: var(--accent);
  flex-shrink: 0;
  margin-top: 2px;
  font-size: 0.6rem;
}

.tl-chips { display: flex; flex-wrap: wrap; gap: 7px; }

/* Education extras */
.edu-meta {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  margin: 10px 0 14px;
}
.edu-meta-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.68rem;
  color: var(--muted);
}
.edu-icon { color: var(--teal); }
.tl-detail {
  font-size: 0.72rem;
  line-height: 1.8;
  color: var(--text-dim);
}

/* Transitions */
.fade-enter-active, .fade-leave-active { transition: opacity 0.25s, transform 0.25s; }
.fade-enter-from, .fade-leave-to { opacity: 0; transform: translateY(12px); }

@media (max-width: 600px) {
  .tl-spine { display: none; }
  .tl-card-top { flex-direction: column; }
}
</style>
