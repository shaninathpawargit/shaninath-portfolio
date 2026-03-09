<template>
  <section class="hero section-pad" id="home">
    <div class="container hero-grid">

      <!-- Left -->
      <div class="hero-left">
        <div class="hero-badge tag">
          <span class="badge-pulse" />
          Senior Software Engineer · 7.5+ Years
        </div>

        <h1 class="hero-name">
          {{ store.personal.name.split(' ')[0] }}
          <em class="name-serif">{{ store.personal.name.split(' ')[1] }}.</em>
        </h1>

        <p class="hero-tagline">{{ store.personal.tagline }}</p>
        <p class="hero-summary">{{ store.personal.summary }}</p>

        <div class="hero-stats">
          <div class="stat" v-for="s in store.stats" :key="s.label">
            <span class="stat-value">{{ s.value }}</span>
            <span class="stat-label">{{ s.label }}</span>
          </div>
        </div>

        <div class="hero-cta">
          <a href="#contact" class="btn btn-primary">Get in touch <span>→</span></a>
          <a href="#experience" class="btn btn-ghost">View timeline</a>
        </div>
      </div>

      <!-- Right: Profile Card -->
      <div class="hero-right">
        <div class="profile-card">
          <div class="pc-glow" />
          <div class="pc-avatar">
            <span>{{ store.personal.initials }}</span>
          </div>
          <div class="pc-name">{{ store.personal.name }}</div>
          <div class="pc-role">{{ store.personal.title }}</div>
          <div class="pc-company">@ InfoVision Inc(formerly Vinz Global) / NICE</div>

          <div class="pc-tags">
            <span class="tag">Angular 18</span>
            <span class="tag">TypeScript</span>
            <span class="tag teal">Open to Work</span>
            <span class="tag">Micro-Frontend</span>
            <span class="tag">State Management</span>
            <span class="tag">RxJS</span>
            <span class="tag teal">Pune, IN</span>
          </div>

          <div class="pc-achievements">
            <div class="achievement" v-for="a in achievements" :key="a.label">
              <span class="achievement-value">{{ a.value }}</span>
              <span class="achievement-label">{{ a.label }}</span>
            </div>
          </div>

          <div class="pc-links">
            <a :href="store.personal.linkedin" target="_blank" class="pc-link">
              <span class="pc-link-icon">in</span>
              LinkedIn Profile
            </a>
            <a :href="store.personal.github" target="_blank" class="pc-link">
              <span class="pc-link-icon">gh</span>
              GitHub
            </a>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
import { usePortfolioStore } from '@/stores/portfolio'
const store = usePortfolioStore()

const achievements = [
  { value: '70–80%', label: 'Bundle size reduced' },
  { value: '30–40%', label: 'Faster data fetching' },
  { value: '60–70%', label: 'CSAT improvement' },
  { value: '80–90%', label: 'Manual work eliminated' },
]
</script>

<style scoped>
.hero { padding-top: 140px; }

.hero-grid {
  display: grid;
  grid-template-columns: 1fr 420px;
  align-items: center;
  gap: 60px;
}

/* Left */
.hero-left {
  display: flex;
  flex-direction: column;
  gap: 28px;
}

.hero-badge {
  width: fit-content;
  display: flex;
  align-items: center;
  gap: 10px;
}
.badge-pulse {
  width: 7px; height: 7px;
  background: var(--accent);
  border-radius: 50%;
  animation: pulsate 2s infinite;
}
@keyframes pulsate {
  0%,100% { box-shadow: 0 0 0 0 rgba(91,138,255,0.5); }
  50%      { box-shadow: 0 0 0 6px rgba(91,138,255,0); }
}

.hero-name {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: clamp(3.2rem, 6vw, 5.8rem);
  line-height: 0.95;
  letter-spacing: -0.035em;
}
.name-serif {
  display: block;
  font-family: var(--font-serif);
  font-style: italic;
  font-weight: 400;
  font-size: 1.05em;
  color: var(--accent);
}

.hero-tagline {
  font-family: var(--font-display);
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--muted);
}

.hero-summary {
  font-size: 0.82rem;
  line-height: 1.9;
  color: var(--text-dim);
  max-width: 520px;
}

.hero-stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 4px;
  padding: 20px 0;
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
}

.stat { display: flex; flex-direction: column; gap: 3px; }
.stat-value {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.6rem;
  color: var(--teal);
  letter-spacing: -0.02em;
}
.stat-label {
  font-size: 0.6rem;
  color: var(--muted);
  letter-spacing: 0.1em;
  text-transform: uppercase;
  line-height: 1.3;
}

.hero-cta { display: flex; gap: 14px; flex-wrap: wrap; }

/* Right - Profile Card */
.profile-card {
  position: relative;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 32px;
  overflow: hidden;
}

.pc-glow {
  position: absolute;
  top: -80px; right: -80px;
  width: 300px; height: 300px;
  background: radial-gradient(circle, rgba(91,138,255,0.12) 0%, transparent 70%);
  pointer-events: none;
}

.pc-avatar {
  width: 72px; height: 72px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), var(--teal));
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1.6rem;
  color: var(--bg);
  margin-bottom: 16px;
  position: relative;
  z-index: 1;
}

.pc-name {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.05rem;
  margin-bottom: 3px;
  position: relative; z-index: 1;
}
.pc-role {
  font-size: 0.7rem;
  color: var(--accent);
  letter-spacing: 0.04em;
}
.pc-company {
  font-size: 0.65rem;
  color: var(--muted);
  margin-bottom: 18px;
}

.pc-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin-bottom: 22px;
}

.pc-achievements {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 22px;
}

.achievement {
  background: var(--surface2);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  padding: 12px;
}
.achievement-value {
  display: block;
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.05rem;
  color: var(--teal);
  line-height: 1;
  margin-bottom: 4px;
}
.achievement-label {
  font-size: 0.58rem;
  color: var(--muted);
  line-height: 1.3;
  letter-spacing: 0.04em;
}

.pc-links { display: flex; flex-direction: column; gap: 8px; }
.pc-link {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 14px;
  background: var(--surface2);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  font-size: 0.68rem;
  color: var(--text-dim);
  transition: var(--transition);
}
.pc-link:hover { border-color: var(--accent); color: var(--accent); }
.pc-link-icon {
  width: 28px; height: 28px;
  background: var(--accent-dim);
  border-radius: 5px;
  display: flex; align-items: center; justify-content: center;
  font-size: 0.6rem;
  color: var(--accent);
  font-family: var(--font-display);
  font-weight: 700;
}

/* Responsive */
@media (max-width: 1024px) {
  .hero-grid { grid-template-columns: 1fr; }
  .hero-right { display: none; }
  .hero-stats { grid-template-columns: repeat(2, 1fr); }
}
@media (max-width: 480px) {
  .hero-stats { grid-template-columns: repeat(2, 1fr); }
}
</style>
