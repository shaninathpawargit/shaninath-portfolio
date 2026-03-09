<template>
  <footer class="footer">
    <div class="container footer-inner">
      <div class="footer-brand">
        <span class="footer-logo">SP<span>.</span></span>
        <span class="footer-sub">Shaninath Pawar · Pune, India</span>
      </div>
      <span class="footer-copy">Crafted with precision · {{ year }}</span>
      <div class="footer-links">
        <a href="https://www.linkedin.com/in/shaninath-pawar-0b95b5189/" target="_blank">LinkedIn</a>
        <a href="https://github.com/shaninathpawargit" target="_blank">GitHub</a>
        <a href="mailto:shaninathpawar.jobs@gmail.com">Email</a>
      </div>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear()
</script>

<style scoped>
.footer {
  border-top: 1px solid var(--border);
  padding: 36px 0;
  position: relative;
  z-index: 1;
}
.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
}
.footer-brand { display: flex; align-items: center; gap: 12px; }
.footer-logo {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1rem;
}
.footer-logo span { color: var(--accent); }
.footer-sub { font-size: 0.65rem; color: var(--muted); letter-spacing: 0.05em; }
.footer-copy { font-size: 0.65rem; color: var(--muted); letter-spacing: 0.05em; }
.footer-links { display: flex; gap: 24px; }
.footer-links a {
  font-size: 0.65rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--muted);
  transition: var(--transition);
}
.footer-links a:hover { color: var(--teal); }
@media (max-width: 600px) {
  .footer-inner { flex-direction: column; text-align: center; }
  .footer-links { justify-content: center; }
}
</style>
