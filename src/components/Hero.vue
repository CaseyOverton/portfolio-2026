<script setup></script>

<template>
  <section id="about" class="hero">
    <div class="container">
      <span class="eyebrow">Hi, I'm</span>
      <h1>Casey Salinas</h1>
      <h2 class="role">Software Engineer</h2>
      <p class="bio">
        I'm a software engineer based in Raleigh, NC with 5+ years of experience
        building accessible, high-quality web applications. My focus spans major
        frontend frameworks &mdash; Vue, React, and Angular &mdash; alongside
        JavaScript and TypeScript, with a strong emphasis on WCAG accessibility,
        code quality, and turning designs into pixel-perfect, production-ready
        interfaces. I studied Full Stack Development at UNC Chapel Hill and
        Computer Science at East Carolina University, giving me a solid
        foundation across the stack.
      </p>
      <div class="actions">
        <a href="#projects" class="btn btn-primary">View Projects</a>
        <a href="#contact" class="btn btn-ghost">Get In Touch</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  padding-top: 120px;
}

.role {
  color: var(--text-dim);
  font-weight: 500;
  font-size: 18px;
  margin-top: 8px;
}

.bio {
  margin-top: 24px;
  max-width: 600px;
  font-size: 16px;
}

.actions {
  display: flex;
  gap: 12px;
  margin-top: 32px;
}

.btn {
  font-size: 14px;
  font-weight: 500;
  padding: 10px 18px;
  border-radius: 6px;
  border: 1px solid var(--border);
  transition: border-color 0.15s, color 0.15s;
}

.btn-primary {
  color: var(--accent);
  border-color: var(--accent-dim);
}

.btn-primary:hover {
  border-color: var(--accent);
}

.btn-ghost {
  color: var(--text-dim);
}

.btn-ghost:hover {
  color: var(--text);
  border-color: var(--text-dim);
}

@media (max-width: 600px) {
  .hero {
    padding-top: 80px;
  }
}
</style>
