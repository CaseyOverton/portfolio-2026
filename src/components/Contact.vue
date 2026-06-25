<script setup>
const year = new Date().getFullYear()
</script>

<template>
  <section id="contact">
    <div class="container">
      <span class="eyebrow">05</span>
      <h2 class="title">Get In Touch</h2>
      <p class="lead">
        I'm currently open to new opportunities — feel free to reach out.
      </p>
      <div class="links">
        <a href="mailto:overtonc1@gmail.com" class="link-primary">overtonc1@gmail.com</a>
        <span class="phone">919-482-5678</span>
      </div>
      <div class="socials">
        <a href="https://github.com/CaseyOverton" target="_blank" rel="noopener">GitHub</a>
        <a href="https://www.linkedin.com/in/casey-overton-salinas-3584151b1" target="_blank" rel="noopener">LinkedIn</a>
      </div>
    </div>
    <footer>
      <div class="container">
        <p>&copy; {{ year }} Casey Salinas</p>
      </div>
    </footer>
  </section>
</template>

<style scoped>
.title {
  font-size: 28px;
  margin-bottom: 16px;
}

.lead {
  font-size: 16px;
  max-width: 480px;
}

.links {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-top: 28px;
  flex-wrap: wrap;
}

.link-primary {
  font-size: 18px;
  font-weight: 500;
  color: var(--accent);
}

.phone {
  font-family: var(--mono);
  font-size: 14px;
  color: var(--text-dim);
}

.socials {
  display: flex;
  gap: 20px;
  margin-top: 20px;
}

.socials a {
  font-size: 14px;
  color: var(--text-dim);
  transition: color 0.15s;
}

.socials a:hover {
  color: var(--text);
}

footer {
  border-top: 1px solid var(--border);
  padding: 24px 0;
  margin-top: 64px;
}

footer p {
  font-size: 13px;
}
</style>
