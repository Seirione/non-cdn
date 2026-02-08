
<script setup>
import { ref } from 'vue';
</script>

<template>
  <header class="header">
    <h1 class="header-title">Welcome to My Website</h1>
    <nav class="nav">
      <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>
</template>



<style scoped>
.header {
  background-color: #4CAF50; /* Green background */
  color: white; /* White text */
  padding: 15px; /* Padding */
  text-align: center; /* Center text */
}

.header-title {
  margin: 0; /* Remove margin */
  font-size: 2em; /* Title font size */
}

.nav {
  margin-top: 10px; /* Space above nav */
}

.nav ul {
  list-style-type: none; /* Remove bullet points */
  padding: 0; /* Remove padding */
}

.nav li {
  display: inline; /* Display inline */
  margin: 0 15px; /* Space between items */
}

.nav a {
  color: white; /* White text */
  text-decoration: none; /* Remove underline */
  font-weight: bold; /* Bold text */
}

.nav a:hover {
  text-decoration: underline; /* Underline on hover */
}
</style>