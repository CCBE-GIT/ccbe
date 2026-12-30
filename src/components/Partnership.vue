<template>
  <NavBar></NavBar>

  <main class="pt">
    <!-- HERO: logo board -->
    <section class="pt-hero" aria-labelledby="pt-heading">
      <div class="pt-hero-text">
        <h1 id="pt-heading" class="pt-title">Our Partnerships & Accreditations</h1>
        <p class="pt-lead">
          The organisations behind the exams, qualifications and recognition
          that CCBE students work towards. Choose a logo to learn more.
        </p>
      </div>

      <ul class="pt-board">
        <li v-for="p in partners" v-show="p.logo" :key="p.id">
          <button
            type="button"
            class="pt-tile"
            :aria-label="'Read about ' + p.name"
            @click="goTo(p.id)"
          >
            <img :src="p.logo" :alt="p.name + ' logo'" />
          </button>
        </li>
      </ul>
    </section>

    <!-- WHY IT MATTERS -->
    <section class="pt-block" aria-labelledby="pt-why">
      <h2 id="pt-why" class="pt-heading">What our partnerships mean for you</h2>
      <p class="pt-intro">
        Learning English is easier to stay with when you know what you are working
        towards. Our partnerships connect classroom lessons with exams and
        assessments that have a clear goal and level.
      </p>
      <ul class="pt-benefits">
        <li v-for="b in benefits" :key="b.title">
          <h3>{{ b.title }}</h3>
          <p>{{ b.text }}</p>
        </li>
      </ul>
    </section>

    <!-- PARTNER DETAILS -->
    <div class="pt-list">
      <article
        v-for="p in partners"
        :id="'partner-' + p.id"
        :key="p.id"
        class="pt-row"
        :class="'is-' + p.id"
      >
        <div v-show="p.logo" class="pt-plate">
          <img :src="p.logo" :alt="p.name + ' logo'" loading="lazy" />
        </div>
        <div class="pt-info">
          <h2 class="pt-name">{{ p.name }}</h2>
          <p class="pt-role">{{ p.role }}</p>
          <p class="pt-desc">{{ p.about }}</p>
          <p class="pt-desc">{{ p.description }}</p>

          <!-- TVEC Branch Registrations -->
          <div v-if="p.registrations" class="pt-registrations">
            <h3>{{ p.registrationTitle }}</h3>

            <ul>
              <li v-for="registration in p.registrations" :key="registration">
                <span class="pt-reg-icon">✓</span>
                {{ registration }}
              </li>
            </ul>
          </div>

          <ul class="pt-points">
            <li v-for="point in p.points" :key="point">{{ point }}</li>
          </ul>
        </div>
      </article>
    </div>

    <!-- STUDY PATH -->
    <section class="pt-band" aria-labelledby="pt-path">
      <div class="pt-block">
        <h2 id="pt-path" class="pt-heading">From first visit to certificate</h2>
        <p class="pt-intro">Four simple steps take you from your first enquiry to your exam.</p>
        <ol class="pt-steps">
          <li v-for="(step, i) in steps" :key="step.title">
            <span class="pt-num" aria-hidden="true">{{ i + 1 }}</span>
            <h3>{{ step.title }}</h3>
            <p>{{ step.text }}</p>
          </li>
        </ol>
      </div>
    </section>

    <!-- RECOGNITION TIMELINE -->
    <section class="pt-block" aria-labelledby="pt-time">
      <h2 id="pt-time" class="pt-heading">Recognition along the way</h2>
        <p class="pt-intro">Milestones that reflect the work of our students and teachers.</p>
      <ol class="pt-timeline">
        <li v-for="m in milestones" :key="m.year">
          <strong>{{ m.year }}</strong>
          <p>{{ m.text }}</p>
        </li>
      </ol>
    </section>

    <!-- QUESTIONS -->
    <section class="pt-block pt-faq" aria-labelledby="pt-questions">
      <h2 id="pt-questions" class="pt-heading">Common questions</h2>
        <p class="pt-intro">Quick answers about courses, exams and how to get started.</p>
      <details v-for="f in faqs" :key="f.q">
        <summary>{{ f.q }}</summary>
        <p>{{ f.a }}</p>
      </details>
    </section>

    <!-- CALL TO ACTION -->
    <section class="pt-cta" aria-labelledby="pt-cta-heading">
      <h2 id="pt-cta-heading">Find the right qualification for you</h2>
      <p>Our team can guide you to the course and exam that fit your goals.</p>
      <div class="pt-buttons">
        <a href="/contact" class="pt-btn pt-btn-dark">Contact us</a>
        <a href="/courses" class="pt-btn pt-btn-line">See our programmes</a>
      </div>
    </section>
  </main>

  <ArrowButton></ArrowButton>
  <ChatBot></ChatBot>
  <FooterPage></FooterPage>
</template>

<script>
import NavBar from "./NavBar.vue";
import FooterPage from "./FooterPage.vue";
import ChatBot from "./ChatBot.vue";
import ArrowButton from "./ArrowButton.vue";

export default {
  name: "PartnershipPage",
  components: { NavBar, FooterPage, ChatBot, ArrowButton },
  data() {
    return {
      benefits: [
        { title: "A clear goal", text: "Each course can lead towards a named exam or assessment, so you know what you are preparing for." },
        { title: "A level you can see", text: "Cambridge English and Trinity GESE are organised by level or grade, which helps you follow your progress." },
        { title: "Skills you use", text: "Reading, writing, listening and speaking all matter for study, work and everyday life." },
      ],
      steps: [
        { title: "Talk to us", text: "Tell us your age, goals and experience with English." },
        { title: "Choose a course", text: "We help you pick a level and the exam that suits it." },
        { title: "Learn and practise", text: "Build your skills in class and practise for the exam format." },
        { title: "Sit the exam", text: "Take your assessment and plan your next level." },
      ],
      milestones: [
        { year: "2023", text: "Emerging Star of the Year recognition for growth in Cambridge English." },
        { year: "2024", text: "British Council Gold Category recognition." },
        { year: "2025", text: "British Council Platinum Category recognition." },
        { year: "2026", text: "Platinum for a second consecutive year, plus LCME Approved Test Centre status." },
      ],
      faqs: [
        { q: "Which exam should I choose?", a: "It depends on your age, level and goal. Contact us and we will guide you to a suitable option." },
        { q: "Can young children join?", a: "Yes. CCBE teaches learners from age 5, and Cambridge Young Learners starts at Pre A1 Starters." },
        { q: "What is Trinity GESE?", a: "Graded Examinations in Spoken English. They focus on speaking and listening." },
        { q: "How do I find exam dates and fees?", a: "Please contact your nearest CCBE branch for current dates and fees." },
      ],
      // Add a new partner by adding one object here
      partners: [
        {
          id: "british-council",
          about: "The UK's international organisation for cultural relations and educational opportunities.",
          name: "British Council",
          logo: require("@/assets/partners/BC.png"),
          role: "Platinum Category Recognition",
          description:
            "CCBE received British Council Platinum Category recognition in 2025 and again in 2026.",
          points: ["Gold Category, 2024", "Platinum Category, 2025 and 2026"],
        },
        {
          id: "cambridge-school",
          about: "A school using Cambridge English exams and materials to support teaching and learning.",
          name: "Cambridge English School",
          logo: require("@/assets/partners/CES.png"),
          role: "Using Cambridge English exams & materials",
          description:
            "Our students learn with Cambridge English materials and work towards Cambridge English exams.",
          points: ["Cambridge English materials", "Cambridge English exams"],
        },
        {
          id: "cambridge",
          about: "A department of the University of Cambridge that produces English learning materials and Cambridge English exams.",
          name: "Cambridge University Press & Assessment",
          logo: require("@/assets/partners/Cambridge.png"),
          role: "Cambridge English Exam Centre",
          description:
            "Our students follow Cambridge English pathways, from young learner levels through to C2 Proficiency.",
          points: ["Pre A1 Starters to C2 Proficiency", "Emerging Star recognition, 2023"],
        },
        {
          id: "linguaskill",
          about: "An online English test from Cambridge that can assess reading, listening, writing and speaking.",
          name: "Linguaskill from Cambridge",
          logo: require("@/assets/partners/Linguaskill.png"),
          role: "Authorised Linguaskill Provider",
          description:
            "A quick, flexible online English test for study and work, taken through CCBE.",
          points: ["Online assessment", "For study and career goals"],
        },
        {
          id: "trinity",
          about: "An international exam board offering qualifications in English language and the performing arts.",
          name: "Trinity College London",
          logo: require("@/assets/partners/Trinity.jpg"),
          role: "Authorised Preparation Centre",
          description:
            "We prepare students for Trinity's Graded Examinations in Spoken English (GESE), building real speaking confidence.",
          points: ["GESE preparation", "Speaking and listening focus"],
        },
        {
          id: "lcme",
          about: "London College of Music Examinations is an exam board whose subjects include music, drama and communication.",
          name: "LCME",
          logo: require("@/assets/partners/lcme1.jpg"),
          role: "LCME Approved Test Centre",
          description:
            "CCBE is officially accepted as an LCME Approved Test Centre.",
          points: ["Approved in 2026", "Sit LCME assessments with CCBE"],
        },
        {
          id: "tvec",
          about:
            "Established under Act No. 20 of 1990, it guides policy and quality in Sri Lanka's tertiary and vocational education.",
          name: "Tertiary and Vocational Education Commission",
          // logo: require("@/assets/partners/TVEC.png"),
          role: "TVEC Approved - Sri Lanka",
          description:
            "TVEC (Tertiary and Vocational Education Commission) is the national regulatory body responsible for overseeing and maintaining quality standards in Sri Lanka's tertiary and vocational education sector. CCBE is a TVEC-approved institution, with registered branches across Sri Lanka.",
          registrationTitle: "TVEC Registration Numbers",
          registrations: [
            "Horana Branch - P03/0192",
            "Galle Branch - P04/0235",
            "Piliyandala Branch - P01/1320",
            "Matara Branch - P05/0154",
            "Kalutara Branch - P03/0193",
            "Ambalangoda Branch - P04/0236",
          ],
          points: ["National Education Body", "Sri Lanka"],
        },
      ],
    };
  },
  mounted() {
    window.scrollTo(0, 0);
  },
  methods: {
    goTo(id) {
      const el = document.getElementById("partner-" + id);
      if (!el) return;
      const reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
      el.scrollIntoView({ behavior: reduce ? "auto" : "smooth", block: "center" });
    },
  },
};
</script>

<style scoped>
.pt {
  font-family: "Poppins", sans-serif;
  background: #fffdf8;
  color: #1b1524;
}
.pt ul { list-style: none; padding: 0; margin: 0; }

/* Hero */
.pt-hero {
  padding: 64px max(20px, 5vw) 72px;
  text-align: center;
  background: linear-gradient(160deg, #fff6d9 0%, #ffe9b0 100%);
}
.pt-hero-text { max-width: 720px; margin: 0 auto 40px; }
.pt-title {
  margin: 0 0 14px;
  font-size: clamp(2.2rem, 6vw, 4.2rem);
  font-weight: 800;
  line-height: 1.08;
  letter-spacing: -1px;
}
.pt-lead { font-size: 1.05rem; line-height: 1.7; margin: 0; }
.pt-board {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 18px;
  max-width: 920px;
  margin: 0 auto !important;
}
.pt-board li { flex: 0 1 210px; }
.pt-tile {
  width: 100%;
  height: 140px;
  padding: 18px;
  background: #fff;
  border: 0;
  border-radius: 90px 90px 16px 16px;
  box-shadow: 0 8px 0 #1b1524;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.pt-tile:hover { transform: translateY(-6px); box-shadow: 0 14px 0 #1b1524; }
.pt-tile img { width: 100%; height: 100%; object-fit: contain; }

/* Partner rows */
.pt-list { max-width: 1100px; margin: 0 auto; padding: 48px 20px 0; }
.pt-row {
  --tone: #ff5f15;
  display: grid;
  grid-template-columns: 5fr 6fr;
  gap: 48px;
  align-items: center;
  margin-bottom: 48px;
  scroll-margin-top: 130px;
}
.pt-row:nth-child(even) .pt-plate { order: 2; }
.pt-row.is-british-council { --tone: #004080; }
.pt-row.is-cambridge-school { --tone: #8a7743; }
.pt-row.is-cambridge { --tone: #b3161d; }
.pt-row.is-linguaskill { --tone: #f5a800; }
.pt-row.is-trinity { --tone: #4a0d42; }
.pt-row.is-lcme { --tone: #023b69; }
.pt-row.is-tvec { --tone: #223a9e; grid-template-columns: 1fr; }
.pt-plate {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 270px;
  padding: 32px;
  background: #fff;
  border: 2px solid var(--tone);
  border-radius: 24px;
  box-shadow: 14px 14px 0 var(--tone);
}
.pt-plate img { max-width: 100%; max-height: 100%; object-fit: contain; }
.pt-name {
  margin: 0 0 6px;
  font-size: clamp(1.4rem, 2.6vw, 2rem);
  font-weight: 800;
  line-height: 1.25;
  color: var(--tone);
}
.is-linguaskill .pt-name { color: #3f3f3f; }
.pt-role { margin: 0 0 14px; font-weight: 600; font-size: 1.05rem; }
.pt-desc { margin: 0 0 18px; line-height: 1.75; color: #4d4654; }
.pt-points { display: flex; flex-wrap: wrap; gap: 10px; }
.pt-points li {
  padding: 7px 16px;
  font-size: 0.85rem;
  font-weight: 600;
  background: #fff3d6;
  border-radius: 999px;
}
/* TVEC Registration Details */
.pt-registrations {
  margin: 24px 0;
  padding: 24px;
  background: #f3f5ff;
  border-left: 4px solid #223a9e;
  border-radius: 12px;
}

.pt-registrations h3 {
  margin-bottom: 16px;
  color: #223a9e;
  font-size: 1.1rem;
}

.pt-registrations ul {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

.pt-registrations li {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.9rem;
  font-weight: 500;
  color: #333;
}

.pt-reg-icon {
  color: #223a9e;
  font-weight: 800;
}

@media (max-width: 600px) {
  .pt-registrations ul {
    grid-template-columns: 1fr;
  }
}
/* Content sections */
.pt-block { max-width: 1100px; margin: 0 auto; padding: 64px 20px 0; }
.pt-heading {
  margin: 0 0 16px;
  text-align: center;
  font-size: clamp(1.5rem, 3.2vw, 2.2rem);
  font-weight: 800;
}
.pt-intro { max-width: 64ch; margin: 0 auto 32px; text-align: center; line-height: 1.75; color: #4d4654; }
.pt h3 { margin: 0 0 8px; font-size: 1.1rem; font-weight: 700; }
.pt-block li p, .pt-faq p { margin: 0; line-height: 1.7; color: #4d4654; }
.pt-benefits, .pt-steps, .pt-timeline {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 24px;
}
.pt-benefits li { padding: 24px; background: #fff3d6; border-radius: 20px; }
.pt-band { margin-top: 16px; padding-bottom: 64px; background: #fff3d6; }
.pt ol { list-style: none; padding: 0; margin: 0; }
.pt-steps li { padding: 24px; background: #fff; border-radius: 20px; }
.pt-num {
  display: grid;
  place-items: center;
  width: 42px;
  height: 42px;
  margin-bottom: 14px;
  font-weight: 800;
  background: #ffc21a;
  border-radius: 50%;
}
.pt-timeline { margin-top: 24px !important; }
.pt-timeline li { padding-top: 18px; border-top: 5px solid #ff8a14; }
.pt-timeline strong { display: block; margin-bottom: 6px; font-size: 1.8rem; color: #c2450a; }
.pt-faq { max-width: 800px; padding-bottom: 72px; }
.pt-faq details { border-bottom: 1px solid #f0d995; }
.pt-faq summary { padding: 18px 0; font-weight: 600; cursor: pointer; }
.pt-faq summary:focus-visible { outline: 3px solid #ff5f15; }
.pt-faq details p { padding-bottom: 18px; }

/* Call to action */
.pt-cta {
  padding: 64px 20px;
  text-align: center;
  color: #fff;
  background: #1b1524;
}
.pt-cta h2 { margin: 0 0 10px; font-size: clamp(1.5rem, 3.4vw, 2.3rem); color: #ffc21a; }
.pt-cta p { margin: 0 0 28px; }
.pt-buttons { display: flex; flex-wrap: wrap; justify-content: center; gap: 14px; }
.pt-btn {
  padding: 13px 30px;
  font-weight: 700;
  text-decoration: none;
  border: 2px solid #ffc21a;
  border-radius: 999px;
}
.pt-btn-dark { background: #ffc21a; color: #1b1524; }
.pt-btn-line { color: #ffc21a; }
.pt-btn:hover { background: #fff; border-color: #fff; color: #1b1524; }

.pt-tile:focus-visible,
.pt-btn:focus-visible { outline: 3px solid #fff; outline-offset: 4px; }

@media (max-width: 800px) {
  .pt-row { grid-template-columns: 1fr; gap: 34px; }
  .pt-row:nth-child(even) .pt-plate { order: 0; }
  .pt-plate { height: 210px; margin-right: 12px; }
  .pt-board li { flex-basis: 140px; }
  .pt-tile { height: 112px; padding: 14px; }
}
@media (prefers-reduced-motion: reduce) {
  .pt-tile { transition: none; }
  .pt-tile:hover { transform: none; }
}
</style>