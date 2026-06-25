<script setup>
const jobs = [
  {
    role: 'Software Engineer (Agile)',
    company: 'Blue Cross NC',
    location: 'Durham, NC',
    period: 'June 2025 — Present',
    points: [
      'Built reusable components and digital features with JavaScript, HTML/SCSS, and Web Components.',
      'Integrated features across Vue, React, Angular, and AEM.',
      'Delivered responsive, WCAG-compliant layouts across mobile, tablet, and desktop breakpoints.',
    ],
  },
  {
    role: 'Software Engineer (Agile)',
    company: 'Blue Acorn iCi',
    location: 'Raleigh, NC',
    period: 'April 2022 — June 2025',
    points: [
      'Developed and maintained AEM-based websites with HTML, CSS, and JavaScript.',
      'Integrated AEM components with React, Vue, and Angular, plus Java on the backend.',
      'Performed unit testing with Jest and jUnit alongside regular code reviews.',
    ],
  },
  {
    role: 'Software Engineer (Agile)',
    company: 'Project Custos',
    location: 'Durham, NC',
    period: 'February 2021 — April 2022',
    points: [
      'Built reusable, scalable components for an iOS/Android app with React Native and TypeScript.',
      'Used Figma for design references and maintained 100% Jest test coverage.',
    ],
  },
]

const education = [
  { degree: 'B.S. Computer Science', school: 'East Carolina University', period: '2012 — 2017' },
  { degree: 'Full Stack Developer Certification', school: 'UNC Chapel Hill', period: '2020 — 2021' },
]
</script>

<template>
  <section id="experience">
    <div class="container">
      <span class="eyebrow">03</span>
      <h2 class="title">Experience</h2>
      <div class="timeline">
        <div v-for="job in jobs" :key="job.company" class="job">
          <div class="job-head">
            <h3>{{ job.role }} &middot; {{ job.company }}</h3>
            <span class="period">{{ job.period }}</span>
          </div>
          <p class="location">{{ job.location }}</p>
          <ul>
            <li v-for="point in job.points" :key="point">{{ point }}</li>
          </ul>
        </div>
      </div>

      <h3 class="edu-title">Education</h3>
      <div class="edu-list">
        <div v-for="item in education" :key="item.degree" class="edu-item">
          <span class="edu-degree">{{ item.degree }}</span>
          <span class="edu-school">{{ item.school }}</span>
          <span class="period">{{ item.period }}</span>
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

.timeline {
  display: flex;
  flex-direction: column;
  gap: 36px;
}

.job-head {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 16px;
  flex-wrap: wrap;
}

.job-head h3 {
  font-size: 16px;
}

.period {
  font-family: var(--mono);
  font-size: 13px;
  color: var(--accent);
  white-space: nowrap;
}

.location {
  font-size: 13px;
  margin-top: 4px;
}

.job ul {
  margin-top: 12px;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.job li {
  font-size: 14px;
  padding-left: 16px;
  position: relative;
}

.job li::before {
  content: '—';
  position: absolute;
  left: 0;
  color: var(--text-dim);
}

.edu-title {
  font-size: 18px;
  margin-top: 56px;
  margin-bottom: 20px;
}

.edu-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.edu-item {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  font-size: 14px;
  align-items: baseline;
}

.edu-degree {
  color: var(--text);
}

.edu-school {
  color: var(--text-dim);
}

.edu-item .period {
  margin-left: auto;
}
</style>
