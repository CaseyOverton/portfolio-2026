<script setup>
const groups = [
  {
    label: 'Frontend',
    items: ['JavaScript', 'TypeScript', 'React', 'Vue', 'Angular', 'HTML/CSS', 'AEM', 'Storybook'],
  },
  {
    label: 'Backend & Cloud',
    items: ['Java', 'REST APIs', 'AWS', 'SQL/NoSQL'],
  },
  {
    label: 'Practices & Tools',
    items: ['Agile', 'WCAG Accessibility', 'Git/GitHub', 'Jenkins', 'Jira', 'Figma'],
  },
]
</script>

<template>
  <section id="skills">
    <div class="container">
      <span class="eyebrow">02</span>
      <h2 class="title">Skills</h2>
      <div class="groups">
        <div v-for="group in groups" :key="group.label" class="group">
          <h3>{{ group.label }}</h3>
          <ul>
            <li v-for="item in group.items" :key="item">{{ item }}</li>
          </ul>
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

.groups {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
}

.group h3 {
  font-size: 14px;
  color: var(--text-dim);
  font-weight: 500;
  margin-bottom: 14px;
}

.group ul {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.group li {
  font-family: var(--mono);
  font-size: 14px;
}

.group li::before {
  content: '› ';
  color: var(--accent);
}

@media (max-width: 600px) {
  .groups {
    grid-template-columns: 1fr;
    gap: 28px;
  }
}
</style>
