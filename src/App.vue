<script setup>
import { ref } from "vue";

const showContact = ref(false);
const showAbout = ref(false);

function toggleContact() {
  showContact.value = !showContact.value;
}

function toggleAbout() {
  showAbout.value = !showAbout.value;
}
</script>

<template>
  <div class="portfolio-container">

    <!-- Top Left Navigation -->
    <div class="top-menu">
      <button @click="toggleAbout">
        {{ showAbout ? "Hide About" : "About Me" }}
      </button>

      <button @click="toggleContact">
        {{ showContact ? "Hide Contact" : "Contact" }}
      </button>
    </div>

    <!-- About Information -->
    <section v-if="showAbout" class="info-box">
      <h2>About Me</h2>
      <p>
        Hello! My name is <strong>Collins Koech</strong>. I am a Computer
        Science student with an interest in web development, programming,
        database management, and solving real-world problems using technology.
        I enjoy learning new programming languages and building modern web
        applications.
      </p>
    </section>

    <!-- Contact Information -->
    <section v-if="showContact" class="info-box">
      <h2>Contact Information</h2>
      <p><strong>Phone:</strong> +254 791404723</p>
      <p><strong>Email:</strong> collohenzo@gmail.com</p>
      <p><strong>Facebook:</strong> Collins Koech Enzo</p>
    </section>

    <!-- Main Header -->
    <header>
      <h1>Collins Koech</h1>
      <p>Computer Science Student</p>
    </header>

    <!-- Skills -->
    <section>
      <h2>Skills</h2>
      <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>JavaScript</li>
        <li>Vue.js</li>
        <li>Python</li>
      </ul>
    </section>

    <!-- Projects -->
    <section>
      <h2>Projects</h2>
      <ul>
        <li>Student Management System</li>
        <li>campanies and schools management systems</li>
        <li>online marketing and selling</li>
      </ul>
    </section>

  </div>
</template>

<style scoped>
.portfolio-container {
  font-family: Arial, sans-serif;
  background: #f4f4f4;
  min-height: 100vh;
  padding: 20px;
}

/* Top Left Buttons */
.top-menu {
  display: flex;
  justify-content: flex-start;
  gap: 15px;
  margin-bottom: 20px;
}

button {
  background: #0077cc;
  color: white;
  border: none;
  padding: 10px 18px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 15px;
}

button:hover {
  background: #005fa3;
}

/* Information boxes */
.info-box {
  background: #ffffff;
  border-left: 5px solid #0077cc;
  padding: 15px;
  margin-bottom: 20px;
  border-radius: 8px;
}

/* Header */
header {
  background: #0077cc;
  color: white;
  text-align: center;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 10px;
}

/* Sections */
section {
  background: white;
  padding: 15px;
  margin-bottom: 10px;
  border-radius: 10px;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  padding: 8px;
}
</style>