<script setup>
import scythePreview from '../assets/scythe-preview.png'

const projects = [
  {
    name: 'Scythe',
    tagline: 'A community space for sports betting discussion',
    description:
      'Scythe lets users browse discussion threads by sport (NFL, NBA, NHL, soccer, tennis), follow live odds, and message other members. It pairs a real-time community feed with a live odds feed so conversations stay grounded in current lines.',
    tech: ['React', 'Vite', 'React Router', 'Firebase Auth', 'Supabase', 'REST APIs'],
    image: scythePreview,
    repo: 'https://github.com/CaseyOverton/Scythe',
    demo: 'https://scythe-ten.vercel.app/',
  },
]
</script>

<template>
  <section id="projects">
    <div class="container">
      <span class="eyebrow">04</span>
      <h2 class="title">Projects</h2>
      <div class="project" v-for="project in projects" :key="project.name">
        <img :src="project.image" :alt="`${project.name} preview`" class="preview" />
        <div class="project-body">
          <h3>{{ project.name }}</h3>
          <p class="tagline">{{ project.tagline }}</p>
          <p class="description">{{ project.description }}</p>
          <ul class="tech">
            <li v-for="t in project.tech" :key="t">{{ t }}</li>
          </ul>
          <div class="links">
            <a :href="project.repo" target="_blank" rel="noopener">Code →</a>
            <a :href="project.demo" target="_blank" rel="noopener">Live demo →</a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.title {
  font-size: 28px;
  margin-bottom: 40px;
}

.project {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: 32px;
  align-items: start;
}

.preview {
  width: 100%;
  border-radius: 8px;
  border: 1px solid var(--border);
  background: var(--surface);
}

.project-body h3 {
  font-size: 20px;
}

.tagline {
  color: var(--accent);
  font-size: 14px;
  margin-top: 6px;
}

.description {
  margin-top: 14px;
  font-size: 14px;
  max-width: 480px;
}

.tech {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 18px;
}

.tech li {
  font-family: var(--mono);
  font-size: 12px;
  padding: 4px 10px;
  border-radius: 4px;
  background: var(--surface);
  border: 1px solid var(--border);
  color: var(--text-dim);
}

.links {
  display: flex;
  gap: 16px;
  margin-top: 20px;
}

.links a {
  font-size: 14px;
  color: var(--text-dim);
  transition: color 0.15s;
}

.links a:hover {
  color: var(--accent);
}

@media (max-width: 600px) {
  .project {
    grid-template-columns: 1fr;
  }
  .preview {
    max-width: 200px;
  }
}
</style>
