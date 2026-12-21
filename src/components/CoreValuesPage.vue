<template>
  <NavBar></NavBar>

  <main class="cvp">
    <header class="cvp-hero" data-aos="fade-up">
      <p class="cvp-eyebrow">Cambridge College of British English</p>
      <h1 class="cvp-title">Our <span>Core Values</span></h1>
      <p class="cvp-intro">
        Four values, one name. Each letter of CCBE stands for a promise we make to every student.
      </p>

      <div class="cvp-letters" aria-hidden="true">
        <span v-for="(v, i) in coreValues" :key="'l' + i" class="cvp-letter">
          {{ v.title.charAt(0) }}
        </span>
      </div>
    </header>

    <section class="cvp-grid" aria-label="CCBE core values">
      <div
        v-for="(v, i) in coreValues"
        :key="v.title"
        class="cvp-item"
        data-aos="fade-up"
        :data-aos-delay="i * 100"
      >
        <article class="cvp-card">
          <span class="cvp-badge" aria-hidden="true">{{ v.title.charAt(0) }}</span>
          <div>
            <h2 class="cvp-name">{{ v.title }}</h2>
            <p class="cvp-desc">{{ v.description }}</p>
          </div>
        </article>
      </div>
    </section>
  </main>

  <div class="home-link-section" data-aos="fade-up">
    <p>Looking for something else?</p>
    <a href="/" class="home-link-btn">Back to Home</a>
    <div class="quick-nav-links">
      <a href="/courses" class="qnl">Our Programmes</a>
      <a href="/about" class="qnl">About CCBE</a>
      <a href="/news" class="qnl">News & Events</a>
    </div>
  </div>

  <ArrowButton></ArrowButton>
  <ChatBot></ChatBot>
  <FooterPage></FooterPage>
</template>

<script>
import NavBar from './NavBar.vue';
import FooterPage from './FooterPage.vue';
import ChatBot from './ChatBot.vue';
import ArrowButton from './ArrowButton.vue';
import AOS from 'aos';
import 'aos/dist/aos.css';

export default {
  name: 'CoreValues',
  components: { NavBar, FooterPage, ChatBot, ArrowButton },
  data() {
    return {
      coreValues: [
        {
          title: 'Competence',
          description: 'We are committed to developing strong skills, knowledge, and the ability to perform effectively in both academic and real-world contexts. Competence, in our philosophy, goes beyond technical mastery—it involves clarity of understanding, discipline, and continuous improvement.',
        },
        {
          title: 'Confidence',
          description: 'We believe confidence is essential for meaningful communication and personal growth. Our goal is to nurture students who trust their abilities, express themselves clearly, and face challenges with a positive mindset.',
        },
        {
          title: 'Benevolence',
          description: 'We foster a learning environment rooted in kindness, respect, and genuine care for others. Benevolence means creating a supportive community where every student feels valued, encouraged, and empowered to succeed.',
        },
        {
          title: 'Excellence',
          description: 'We are dedicated to achieving the highest standards in education, continuously striving for outstanding results and quality in all that we do. Excellence is not a one-time achievement but an ongoing journey of growth, commitment, and refinement.',
        },
      ],
    };
  },
  mounted() {
    AOS.init();
  },
};
</script>

<style scoped>
.cvp {
  padding: 64px 20px 56px;
  background: linear-gradient(180deg, #fffdf8 0%, #fff6d6 100%);
}

.cvp-hero {
  max-width: 760px;
  margin: 0 auto 48px;
  text-align: center;
}
.cvp-eyebrow {
  margin: 0 0 8px;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: #b4561c;
}
.cvp-title {
  margin: 0;
  font-size: clamp(2rem, 4.5vw, 3rem);
  font-weight: 800;
  text-transform: uppercase;
  color: #fbb700;
}
.cvp-title span { color: #ff5f15; }
.cvp-intro {
  margin: 14px auto 28px;
  font-size: 1.1rem;
  line-height: 1.7;
  color: #555;
}

.cvp-letters {
  display: flex;
  justify-content: center;
  gap: 12px;
}
.cvp-letter {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 64px;
  height: 64px;
  font-size: 2rem;
  font-weight: 800;
  color: #fff;
  background: linear-gradient(135deg, #fbb700, #ff5f15);
  border-radius: 16px;
  box-shadow: 0 8px 18px rgba(255, 95, 21, 0.25);
}

.cvp-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
  max-width: 1100px;
  margin: 0 auto;
}
.cvp-card {
  display: flex;
  align-items: flex-start;
  gap: 22px;
  height: 100%;
  box-sizing: border-box;
  padding: 32px 28px;
  background: #fff;
  border: 1px solid #f6e4b0;
  border-top: 5px solid #fbb700;
  border-radius: 20px;
  box-shadow: 0 10px 28px rgba(17, 17, 17, 0.07);
  transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
}
.cvp-card:hover {
  transform: translateY(-6px);
  border-color: #ff5f15;
  box-shadow: 0 18px 36px rgba(255, 95, 21, 0.18);
}
.cvp-badge {
  flex: 0 0 auto;
  font-size: 4.5rem;
  font-weight: 800;
  line-height: 0.9;
  color: #ff5f15;
}
.cvp-name {
  margin: 0 0 10px;
  font-size: 1.5rem;
  font-weight: 800;
  color: #111;
}
.cvp-desc {
  margin: 0;
  font-size: 1rem;
  line-height: 1.75;
  color: #555;
}

.home-link-section {
  padding: 32px 0 16px;
  text-align: center;
}
.home-link-section > p {
  margin-bottom: 12px;
  color: #888;
}
.home-link-btn {
  display: inline-block;
  padding: 11px 28px;
  font-weight: 700;
  color: #fff;
  text-decoration: none;
  background: #fbb700;
  border-radius: 50px;
}
.home-link-btn:hover { background: #e0a500; }
.quick-nav-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 12px;
  margin-top: 16px;
}
.qnl {
  padding: 5px 14px;
  font-size: 0.85rem;
  color: #ff5f15;
  text-decoration: none;
  border: 1px solid rgba(255, 95, 21, 0.25);
  border-radius: 30px;
}
.qnl:hover {
  color: #fff;
  background: #ff5f15;
}

@media (max-width: 800px) {
  .cvp-grid { grid-template-columns: 1fr; }
}
@media (max-width: 480px) {
  .cvp-letter { width: 52px; height: 52px; font-size: 1.6rem; }
  .cvp-card { flex-direction: column; gap: 12px; padding: 26px 22px; }
}
@media (prefers-reduced-motion: reduce) {
  .cvp-card { transition: none; }
  .cvp-card:hover { transform: none; }
}
</style>