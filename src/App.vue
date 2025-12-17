<template>
  <div class="app">
    <!-- NAVBAR -->
    <nav class="navbar">
      <h2 class="logo">My Portfolio</h2>
      <ul>
        <li @click="section = 'home'">Home</li>
        <li @click="section = 'skills'">Skills</li>
        <li @click="section = 'projects'">Projects</li>
        <li @click="section = 'contact'">Contact</li>
      </ul>
    </nav>

    <!-- CONTENT -->
    <transition name="fade" mode="out-in">
      <section :key="section" class="container">

        <!-- HOME -->
        <div v-if="section === 'home'" class="home">
          <img src="./assets/profile.jpg" class="avatar" />
          <h1>{{ name }}</h1>
          <p class="role">{{ role }}</p>
          <p class="about">{{ about }}</p>
        </div>

        <!-- SKILLS -->
        <div v-if="section === 'skills'">
          <h2 class="title">Skills</h2>
          <div class="grid">
            <div class="card" v-for="skill in skills" :key="skill.name">
              <h3>{{ skill.name }}</h3>
              <p>{{ skill.description }}</p>
            </div>
          </div>
        </div>

        <!-- PROJECTS -->
        <div v-if="section === 'projects'">
          <h2 class="title">Projects</h2>
          <div class="grid">
            <div class="card" v-for="project in projects" :key="project.name">
              <h3>{{ project.name }}</h3>
              <p>{{ project.description }}</p>
              <div class="tech">
                <span v-for="tech in project.tech" :key="tech">{{ tech }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- CONTACT -->
        <div v-if="section === 'contact'" class="contact">
          <h2 class="title">Contact Me</h2>
          <div class="contact-card">
            <form @submit.prevent="sendMessage">
              <input type="text" placeholder="Your Name" v-model="contact.name" required />
              <input type="email" placeholder="Your Email" v-model="contact.email" required />
              <textarea placeholder="Your Message" v-model="contact.message" required></textarea>
              <button type="submit">Send Message</button>
            </form>
          </div>
        </div>

      </section>
    </transition>

    <!-- FOOTER -->
    <footer class="footer">
      <p>© {{ new Date().getFullYear() }} {{ name }}. All rights reserved.</p>
      <p class="footer-sub">
        Built with ❤️ using Vue.js
      </p>
    </footer>
  </div>
</template>

<script>
export default {
  data() {
    return {
      section: "home",

      name: "Wanki Alane",
      role: "Frontend Developer",
      about:
        "I am a passionate frontend developer who specializes in building modern, responsive, and user-friendly web applications using Vue.js. I enjoy turning ideas into beautiful digital experiences.",

      skills: [
        { name: "HTML & CSS", description: "Responsive layouts and modern UI design." },
        { name: "JavaScript", description: "Dynamic functionality and logic." },
        { name: "Vue.js", description: "Component-based SPA development." },
        { name: "Git & GitHub", description: "Version control and collaboration." }
      ],

      projects: [
        {
          name: "Personal Portfolio",
          description: "A modern animated portfolio website.",
          tech: ["Vue.js", "Vite", "CSS"]
        },
        {
          name: "E-commerce App",
          description: "Product listing and shopping cart system.",
          tech: ["Vue.js", "JavaScript", "LocalStorage"]
        },
        {
          name: "School Management System",
          description: "Student and course management platform.",
          tech: ["HTML", "CSS", "JavaScript"]
        }
      ],

      contact: {
        name: "",
        email: "",
        message: ""
      }
    }
  },

  methods: {
    sendMessage() {
      alert("Message sent successfully!");
      this.contact.name = "";
      this.contact.email = "";
      this.contact.message = "";
    }
  }
}
</script>

<style scoped>
/* GLOBAL */
.app {
  background: linear-gradient(135deg, #4f46e5, #0f172a);
  min-height: 100vh;
  color: white;
  display: flex;
  flex-direction: column;
}

/* NAVBAR */
.navbar {
  background: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(10px);
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.navbar ul {
  list-style: none;
  display: flex;
  gap: 1.5rem;
}

.navbar li {
  cursor: pointer;
  font-weight: bold;
}

.navbar li:hover {
  color: #a5b4fc;
}

.logo {
  color: #a5b4fc;
}

/* CONTAINER */
.container {
  flex: 1;
  max-width: 1200px;
  margin: auto;
  padding: 3rem 1.5rem;
}

/* HOME */
.home {
  text-align: center;
}

.avatar {
  width: 230px;
  height: 230px;
  border-radius: 50%;
  border: 6px solid #a5b4fc;
  margin-bottom: 1.5rem;
}

.role {
  color: #a5b4fc;
  font-size: 1.2rem;
  font-weight: bold;
}

.about {
  max-width: 800px;
  margin: 1.5rem auto;
  line-height: 1.7;
}

/* TITLES */
.title {
  text-align: center;
  margin-bottom: 2.5rem;
}

/* GRID */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

/* CARDS */
.card {
  background: rgba(255, 255, 255, 0.1);
  padding: 2.5rem;
  border-radius: 18px;
  min-height: 240px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.3);
  transition: transform 0.3s;
}

.card:hover {
  transform: translateY(-10px);
}

/* TECH TAGS */
.tech {
  margin-top: 1.2rem;
}

.tech span {
  display: inline-block;
  background: #a5b4fc;
  color: black;
  padding: 0.4rem 0.8rem;
  border-radius: 20px;
  margin: 0.2rem;
  font-size: 0.85rem;
}

/* CONTACT */
.contact {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.contact-card {
  background: rgba(255, 255, 255, 0.1);
  padding: 2.5rem;
  border-radius: 18px;
  width: 100%;
  max-width: 520px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.3);
}

.contact-card input,
.contact-card textarea {
  width: 100%;
  padding: 0.9rem;
  margin-bottom: 1rem;
  border-radius: 10px;
  border: none;
  outline: none;
}

/* FOOTER */
.footer {
  text-align: center;
  padding: 1.5rem;
  background: rgba(0, 0, 0, 0.4);
  font-size: 0.9rem;
}

.footer-sub {
  color: #a5b4fc;
  margin-top: 0.3rem;
}

/* ANIMATION */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.4s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
