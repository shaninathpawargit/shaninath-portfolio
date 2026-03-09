<template>
  <section class="section-pad" id="contact">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">Contact</h2>
        <div class="section-rule" />
      </div>

      <div class="contact-grid">
        <!-- Left -->
        <div class="contact-left">
          <h2 class="contact-headline">
            Let's build<br/>
            <em class="contact-em">something great.</em>
          </h2>
          <p class="contact-body">
            Open to senior frontend engineering roles, architecture consulting, and high-impact Angular projects. Based in Pune, India — available globally for remote opportunities.
          </p>

          <div class="contact-links">
            <a
              v-for="link in contactLinks"
              :key="link.label"
              :href="link.href"
              :target="link.external ? '_blank' : undefined"
              class="contact-link"
            >
              <div class="cl-icon">{{ link.icon }}</div>
              <div class="cl-text">
                <span class="cl-label">{{ link.label }}</span>
                <span class="cl-value">{{ link.value }}</span>
              </div>
              <span class="cl-arrow">→</span>
            </a>
          </div>
        </div>

        <!-- Right -->
        <div class="contact-right">
          <div class="info-card card">
            <h3 class="info-title">Languages</h3>
            <div class="lang-list">
              <div class="lang-item" v-for="l in store.languages" :key="l.name">
                <span class="lang-name">{{ l.name }}</span>
                <div class="lang-bars">
                  <span
                    class="lang-bar"
                    v-for="n in 5"
                    :key="n"
                    :class="{ filled: n <= l.bars }"
                  />
                </div>
                <span class="lang-level">{{ l.level }}</span>
              </div>
            </div>

            <h3 class="info-title" style="margin-top: 28px;">Interests</h3>
            <div class="interests">
              <div class="interest" v-for="i in store.interests" :key="i.label">
                <span class="interest-icon">{{ i.icon }}</span>
                {{ i.label }}
              </div>
            </div>

            <div class="location-box">
              <span class="loc-icon">◎</span>
              <div>
                <div class="loc-label">Location</div>
                <div class="loc-value">Pune, Maharashtra, India</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { usePortfolioStore } from '@/stores/portfolio'
const store = usePortfolioStore()

const contactLinks = [
  {
    icon: '✉',
    label: 'Email',
    value: 'shaninathpawar.jobs@gmail.com',
    href: 'mailto:shaninathpawar.jobs@gmail.com',
    external: false,
  },
  {
    icon: '📱',
    label: 'Phone',
    value: '+91 8381025113',
    href: 'tel:+918381025113',
    external: false,
  },
  {
    icon: 'in',
    label: 'LinkedIn',
    value: 'shaninath-pawar-0b95b5189',
    href: 'https://www.linkedin.com/in/shaninath-pawar-0b95b5189/',
    external: true,
  },
  {
    icon: '⌥',
    label: 'GitHub',
    value: 'shaninathpawargit',
    href: 'https://github.com/shaninathpawargit',
    external: true,
  },
]
</script>

<style scoped>
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 64px;
  align-items: start;
}

/* Left */
.contact-headline {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: clamp(2.2rem, 4vw, 3.6rem);
  line-height: 1.05;
  letter-spacing: -0.03em;
  margin-bottom: 22px;
}
.contact-em {
  font-family: var(--font-serif);
  font-style: italic;
  font-weight: 400;
  color: var(--accent);
  font-size: 1.05em;
}

.contact-body {
  font-size: 0.8rem;
  line-height: 1.9;
  color: var(--text-dim);
  margin-bottom: 36px;
}

.contact-links {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.contact-link {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 18px;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  transition: var(--transition);
}
.contact-link:hover {
  border-color: var(--accent);
  background: var(--accent-dim);
  transform: translateX(6px);
}
.contact-link:hover .cl-arrow { color: var(--accent); }

.cl-icon {
  width: 38px; height: 38px;
  background: var(--accent-dim);
  border-radius: var(--radius-sm);
  display: flex; align-items: center; justify-content: center;
  font-size: 0.85rem;
  color: var(--accent);
  font-family: var(--font-display);
  font-weight: 700;
  flex-shrink: 0;
}
.cl-text { flex: 1; display: flex; flex-direction: column; gap: 2px; }
.cl-label {
  font-size: 0.58rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--muted);
}
.cl-value { font-size: 0.72rem; color: var(--teal); }
.cl-arrow { color: var(--muted); transition: var(--transition); }

/* Right */
.info-title {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: var(--muted);
  margin-bottom: 16px;
}

.lang-list { display: flex; flex-direction: column; gap: 14px; }

.lang-item {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}
.lang-name {
  font-size: 0.75rem;
  font-family: var(--font-display);
  font-weight: 600;
  min-width: 72px;
}
.lang-bars {
  display: flex;
  gap: 4px;
}
.lang-bar {
  width: 22px; height: 3px;
  border-radius: 2px;
  background: var(--surface2);
  border: 1px solid var(--border);
  transition: var(--transition);
}
.lang-bar.filled { background: var(--accent); border-color: var(--accent); }
.lang-level {
  font-size: 0.6rem;
  color: var(--muted);
  margin-left: auto;
  letter-spacing: 0.05em;
}

.interests {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}
.interest {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 14px;
  background: var(--surface2);
  border: 1px solid var(--border);
  border-radius: 100px;
  font-size: 0.65rem;
  color: var(--text-dim);
}
.interest-icon { font-size: 0.75rem; color: var(--teal); }

.location-box {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-top: 24px;
  padding: 16px;
  background: var(--surface2);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
}
.loc-icon { font-size: 1.2rem; color: var(--teal); }
.loc-label { font-size: 0.6rem; color: var(--muted); letter-spacing: 0.1em; text-transform: uppercase; }
.loc-value { font-size: 0.75rem; color: var(--text); margin-top: 2px; }

@media (max-width: 900px) {
  .contact-grid { grid-template-columns: 1fr; gap: 40px; }
}
</style>
