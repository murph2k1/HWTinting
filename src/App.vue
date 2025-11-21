<template>
  <div id="app">
    <!-- HERO -->
    <section id="hero" class="hero">
      <!-- NAVBAR OVERLAY -->
      <header class="navbar">
        <div class="logo">
          <img
            src="./assets/logo-transparent.png"
            alt="Highway Window Tinting"
            class="logo-img"
          />
        </div>
        <div class="center-nav">
          <div class="mobile-toggle" @click="toggleNav">☰</div>
          <nav :class="{ open: navOpen }" id="nav-menu">
            <a href="#hero">Home</a>
            <a href="#services">Services</a>
            <a href="#about">About</a>
            <a href="#cta">Quote</a>
            <a href="#contact">Contact</a>
          </nav>
        </div>

        <div class="social-links">
          <a href="https://instagram.com" target="_blank" class="insta-link">
            <img
              src="./assets/instagram-colorless.svg"
              alt="Instagram"
              class="insta-icon"
            />
          </a>
        </div>
      </header>

      <!-- HERO TEXT -->
      <h1>Highway Window Tinting</h1>
    </section>

    <!-- SERVICES -->
    <section id="services" class="services">
      <div class="benefits-header">
        <img
          src="./assets/hitek-logo.png"
          alt="HiTek Automotive Film"
          class="benefits-hitek-logo"
        />

        <div class="benefits-header-text">
          <h2>Premium Tint Benefits</h2>
          <p>
            We proudly install HiTek Automotive Film for its unmatched UV
            protection, heat rejection, long-term clarity, and industry-leading
            durability. High quality that lasts for years.
          </p>
        </div>
      </div>

      <div class="card-container">
        <div class="benefit-card">
          <div class="icon-area">
            <img
              src="./assets/sun.png"
              alt="Highway Window Tinting"
              class="logo-img"
            />
          </div>
          <h3>UV Protection</h3>
          <p>
            Blocks up to 99% of harmful UV rays to protect your skin and
            interior.
          </p>
        </div>

        <div class="benefit-card">
          <div class="icon-area">
            <img
              src="./assets/fire.jpg"
              alt="Highway Window Tinting"
              class="logo-img"
            />
          </div>
          <h3>Heat Reduction</h3>
          <p>
            Stay cooler with heat-rejection film that improves comfort
            year-round.
          </p>
        </div>

        <div class="benefit-card">
          <div class="icon-area">
            <img
              src="./assets/Glare.jpg"
              alt="Highway Window Tinting"
              class="logo-img"
            />
          </div>
          <h3>Glare Reduction</h3>
          <p>Darker windows keep other peoples lights out of your eyes.</p>
        </div>

        <div class="benefit-card last-card">
          <div class="icon-area">
            <img
              src="./assets/warrant.jpg"
              alt="Highway Window Tinting"
              class="logo-img"
            />
          </div>
          <h3>Lifetime Warranty</h3>
          <p>
            Give your vehicle a sleek, professional, premium look instantly.
          </p>
        </div>
      </div>
    </section>

    <section class="owner-bio-section" id="about">
      <div class="owner-bio-container">
        <!-- LEFT: IMAGES -->
        <div class="owner-images">
          <img
            src="./assets/a.jpg"
            class="owner-img main"
            alt="Business Owner"
          />
          <img
            src="./assets/a.jpg"
            class="owner-img small"
            alt="Business Owner"
          />
        </div>

        <!-- RIGHT: BIO CONTENT -->
        <div class="owner-content">
          <h2>Meet the Owner</h2>

          <p class="bio-text">
            <strong>Highway Window Tinting</strong> is led by an owner whose
            passion for automotive film began in the garage with his father —
            learning the value of precision, patience, and doing every job the
            right way. Today, he brings that same commitment to every vehicle,
            treating each customer’s car as if it were his own.
          </p>

          <div class="traits-grid">
            <div class="trait-card">Attention to Detail</div>
            <div class="trait-card">Trustworthy & Honest</div>
            <div class="trait-card">Highly Skilled</div>
            <div class="trait-card">Customer-Focused</div>
          </div>

          <p class="bio-text bottom">
            With years of hands-on experience and a genuine love for the craft,
            he delivers window tinting that not only looks incredible but lasts.
            His goal is simple: ensure every customer leaves confident,
            satisfied, and excited about their vehicle.
          </p>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section id="cta" class="cta">
      <h2>Get a Free Quote</h2>
      <p>
        Fill out your details below and we'll reach out with a custom tinting
        quote.
      </p>
      <button @click="scrollToContact">Get Started</button>
    </section>

    <section class="estimate-section">
      <div class="estimate-container">
        <!-- LEFT: INPUT FORM -->
        <div class="estimate-inputs">
          <h2>Instant Tint Estimate</h2>

          <label>Car Type</label>
          <select v-model="carType">
            <option value="">Select</option>
            <option value="sedan">Sedan</option>
            <option value="suv">SUV</option>
            <option value="truck">Truck</option>
            <option value="coupe">Coupe</option>
          </select>

          <label>Windows to Tint</label>
          <select v-model="windows">
            <option value="">Select</option>
            <option value="front">Front Only</option>
            <option value="rear">Rear Half</option>
            <option value="full">Full Car</option>
          </select>

          <label>Tint Material</label>
          <select v-model="material">
            <option value="">Select</option>
            <option value="dyed">Dyed Film (Basic)</option>
            <option value="carbon">Carbon Film (Mid Tier)</option>
            <option value="ceramic">Ceramic Film (Premium)</option>
          </select>
        </div>

        <!-- RIGHT: PRICE OUTPUT -->
        <div class="estimate-output">
          <div class="estimate-box">
            <h3>Estimated Price</h3>
            <p id="estimatePrice">{{ formattedPrice }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CONTACT -->

    <form
      action="https://formsubmit.co/0b1664408dc09d020c0608a72a3f4e8f"
      method="POST"
      class="contact-form"
      @submit="checkForm"
    >
      <!-- FormSubmit hidden fields -->
      <input type="hidden" name="_captcha" value="false" />
      <input type="hidden" name="_subject" :value="emailSubject" />

      <!-- Optional: redirect after submit -->
      <input
        type="hidden"
        name="_next"
        value="http://localhost:5173/#contact"
      />

      <!-- User Inputs -->
      <input
        type="text"
        name="Name"
        v-model="form.name"
        placeholder="Your Name"
        required
      />

      <input
        type="email"
        name="Email"
        v-model="form.email"
        placeholder="Your Email"
        @input="validateEmail"
        :class="{ invalid: emailInvalid }"
        required
      />

      <input
        type="text"
        name="Car"
        v-model="form.car"
        placeholder="Car Make & Model"
        required
      />

      <textarea
        name="Details"
        v-model="form.details"
        placeholder="Additional Details"
        rows="5"
        required
      ></textarea>

      <button type="submit" :disabled="!formValid">Submit</button>
    </form>
  </div>

  <footer class="site-footer">
    <div class="footer-container">
      <!-- LEFT: Copyright -->
      <div class="footer-left">
        &copy; 2025 Highway Window Tinting. All Rights Reserved.
      </div>

      <!-- CENTER: Footer navigation -->
      <div class="footer-center">
        <a href="#hero">Home</a>
        <a href="#services">Services</a>
        <a href="#cta">Quote</a>
        <a href="#contact">Contact</a>
      </div>

      <!-- RIGHT: Social media -->
      <div class="footer-right">
        <a href="https://instagram.com" target="_blank" class="insta-link">
          <img
            src="./assets/instagram-colorless.svg"
            alt="Instagram"
            class="insta-icon"
          />
        </a>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { reactive, ref, computed } from "vue";

// ---------------------------
// Form state
// ---------------------------
const form = reactive({
  name: "",
  email: "",
  car: "",
  details: "",
});

const emailInvalid = ref(false);

// ---------------------------
// Validation
// ---------------------------
const formValid = computed(
  () =>
    form.name && form.email && form.car && form.details && !emailInvalid.value
);

function validateEmail() {
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  emailInvalid.value = !regex.test(form.email);
}

// ---------------------------
// Email customization
// ---------------------------
const emailSubject = "New Quote Request";

// You can edit this function to change the email body
function buildEmailBody(form) {
  return `
New Quote Request from Highway Window Tinting:

Name: ${form.name}
Email: ${form.email}
Car: ${form.car}
Details: ${form.details}

Thank you!
`;
}

// ---------------------------
// Submit handler
// ---------------------------
function checkForm(event) {
  if (!formValid.value) {
    event.preventDefault();
    alert("Please fill all fields correctly.");
    return;
  }

  // Add a hidden _body field for FormSubmit with custom content
  const existingBody = event.target.querySelector('input[name="_body"]');
  if (existingBody) {
    existingBody.value = buildEmailBody(form);
  } else {
    const input = document.createElement("input");
    input.type = "hidden";
    input.name = "_body";
    input.value = buildEmailBody(form);
    event.target.appendChild(input);
  }
}

// ---------------------------
// PRICE TABLES
// ---------------------------
const carPrices = {
  sedan: 0,
  coupe: 10,
  suv: 30,
  truck: 20,
};

const windowPrices = {
  front: 120,
  rear: 160,
  full: 240,
};

const materialPrices = {
  dyed: 0,
  carbon: 40,
  ceramic: 120,
};

// ---------------------------
// REACTIVE STATE
// ---------------------------
const carType = ref("");
const windows = ref("");
const material = ref("");

// ---------------------------
// COMPUTED ESTIMATE
// ---------------------------
const estimate = computed(() => {
  if (!carType.value || !windows.value || !material.value) return 0;

  return (
    carPrices[carType.value] +
    windowPrices[windows.value] +
    materialPrices[material.value]
  );
});

const formattedPrice = computed(() => `$${estimate.value}`);
</script>

<style>
body,
html {
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
  scroll-behavior: smooth;
  overflow-x: hidden;
  font-family: var(--font-base);
  font-size: var(--font-size-base);
  line-height: 1.5;
  color: #111;
  -webkit-font-smoothing: antialiased;
}

/* HERO */
.hero {
  position: relative; /* container for absolute navbar */
  width: 100%;
  height: 100vh;
  background: url("./assets/corvette.jpg") center/cover no-repeat;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
}

/* HERO TEXT */
.hero h1 {
  background: rgba(0, 0, 0, 0.5);
  color: #fff;
  padding: 20px 40px;
  font-size: 2.5rem;
  border-radius: 4px;
  z-index: 1;
}

/* NAVBAR OVER HERO */
.navbar {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  padding: 10px 20px;
  background: rgba(0, 0, 0, 0.3); /* semi-transparent overlay */
  color: #fff;
  z-index: 10;
}

.logo {
  margin-right: auto;
}

.center-nav {
  display: flex;
  gap: 20px;
  margin: 0 auto; /* centers the middle group */
}

.social-links {
  margin-left: auto;
  display: flex;
  gap: 15px;
  margin-right: 20px;
}
.insta-icon {
  width: 28px;
  height: 28px;
  object-fit: contain;
  cursor: pointer;
  transition: opacity 0.2s ease;
  color: red;
  fill: white;
  /* filter: brightness(0) invert(1); */
  filter: invert(90%) brightness(110%);
  transition: transform 0.2s ease, opacity 0.2s ease, background 0.2s ease;
}
.insta-icon:hover {
  opacity: 0.8;
  transform: scale(1.08);
  background: rgba(255, 255, 255, 0.15);
}

.logo-img {
  height: 100px;
  object-fit: contain;
}
.logo {
  justify-self: start;
}

nav {
  display: flex;
  gap: 20px;
  align-items: center;
}

nav a {
  color: #fff;
  text-decoration: none;
  font-size: 0.9rem;
}

nav a:hover {
  opacity: 0.6;
}

.mobile-toggle {
  display: none;
  font-size: 1.8rem;
  cursor: pointer;
}

.section-title {
  text-align: center;
  margin-bottom: 30px;
  font-size: 2rem;
  font-weight: bold;
  color: var(--text);
}

/* Benefit Cards */
.benefits-header {
  display: flex;
  align-items: center;
  gap: 20px;
  max-width: 1000px;
  margin: 0 auto 40px auto;
  padding: 0 20px;
}

.benefits-hitek-logo {
  height: 70px;
  width: auto;
  object-fit: contain;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.4));
}

.benefits-header-text h2 {
  margin: 0;
  font-size: 1.9rem;
  font-weight: 700;
  color: var(--text); /* adjust to #fff if your background is dark */
}

.benefits-header-text p {
  margin: 6px 0 0 0;
  font-size: 1rem;
  max-width: 600px;
  line-height: 1.4;
  color: var(--text);
}

/* Responsive */
@media (max-width: 768px) {
  .benefits-header {
    flex-direction: column;
    text-align: center;
  }
  .benefits-hitek-logo {
    height: 60px;
  }
  .benefits-header-text h2 {
    font-size: 1.6rem;
  }
}

.owner-bio-section {
  padding: 80px 20px;
  background: #fff;
}

.owner-bio-container {
  max-width: 1200px;
  margin: auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 50px;
}

/* IMAGE COLUMN */
.owner-images {
  width: 45%;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.owner-img {
  width: 100%;
  border-radius: 14px;
  object-fit: cover;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.15);
}

.owner-img.main {
  height: 360px;
}

.owner-img.small {
  height: 200px;
  opacity: 0.95;
}

/* TEXT COLUMN */
.owner-content {
  width: 50%;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.owner-content h2 {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 10px;
}

.bio-text {
  font-size: 1.1rem;
  line-height: 1.6;
}

.traits-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 12px;
  margin: 20px 0;
}

.trait-card {
  background: #f8f8f8;
  padding: 14px;
  text-align: center;
  font-weight: 600;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  border: 1px solid #e6e6e6;
}

.bio-text.bottom {
  margin-top: 10px;
}

/* MOBILE */
@media (max-width: 768px) {
  .owner-bio-container {
    flex-direction: column;
    gap: 40px;
  }

  .owner-images,
  .owner-content {
    width: 100%;
  }
}

.benefit-card {
  background: #1b1b1b; /* automotive dark */
  color: #fff;
  border-radius: 10px;
  padding: 20px;
  height: 300px;
  box-shadow: 0 3px 12px rgba(0, 0, 0, 0.4);
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
  border: 1px solid rgba(255, 255, 255, 0.04);
}

.benefit-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.6);
}

.icon-area {
  width: 80px;
  height: 80px;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 50%;
  margin-bottom: 20px;
}

.benefit-card h3 {
  font-size: 1.2rem;
  color: var(--brand-accent);
  margin-bottom: 10px;
}

.benefit-card p {
  font-size: 0.9rem;
  opacity: 0.85;
  line-height: 1.4;
}

.last-card {
  background-color: #ebbc02;
}

.estimate-section {
  padding: 80px 20px;
  background: #f8f8f8;
}

.estimate-container {
  max-width: 1100px;
  margin: auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.estimate-inputs {
  width: 45%;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.estimate-inputs h2 {
  margin-bottom: 10px;
  font-size: 1.8rem;
}

.estimate-inputs label {
  font-weight: 600;
}

.estimate-inputs select {
  padding: 10px;
  font-size: 1rem;
  border-radius: 6px;
  border: 1px solid #aaa;
}

.estimate-output {
  width: 45%;
  display: flex;
  justify-content: center;
}

.estimate-box {
  background: white;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  text-align: center;
  width: 70%;
}

.estimate-box h3 {
  margin-bottom: 10px;
  font-size: 1.5rem;
}

#estimatePrice {
  font-size: 2.4rem;
  font-weight: bold;
  color: #0077cc;
}

/* Mobile */
@media (max-width: 768px) {
  .estimate-container {
    flex-direction: column;
    gap: 40px;
  }

  .estimate-inputs,
  .estimate-output {
    width: 100%;
  }

  .estimate-box {
    width: 100%;
  }
}

/* Container (you already have this, but improved) */
.card-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 25px;
  max-width: 1200px;
  margin: auto;
  padding: 0 20px;
}

/* CTA */
.cta {
  padding: 80px 20px;
  background: #111;
  color: #fff;
  text-align: center;
}

.cta button {
  margin-top: 20px;
  padding: 12px 24px;
  border: none;
  background: #ffcc00;
  border-radius: 4px;
  cursor: pointer;
}

/* contact */
.contact-form input,
.contact-form textarea {
  display: block;
  width: 100%;
  margin-bottom: 12px;
  padding: 10px;
  border-radius: 4px;
  border: 1px solid #ccc;
}

.contact-form input.invalid {
  border: 2px solid red;
}

.contact-form button {
  padding: 12px 24px;
  background: #ffcc00;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.contact-form button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* MOBILE */
@media (max-width: 768px) {
  nav {
    position: absolute;
    top: 60px;
    right: 0;
    background: rgba(0, 0, 0, 0.9);
    flex-direction: column;
    align-items: flex-start;
    padding: 20px;
    display: none;
  }
  nav.open {
    display: flex;
  }
  .mobile-toggle {
    display: block;
  }
}

.site-footer {
  background: #111;
  color: #fff;
  padding: 30px 20px;
  font-size: 0.9rem;
  margin-top: 5rem;
}

.footer-container {
  max-width: 1200px;
  margin: auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}

/* Footer sections */
.footer-left,
.footer-center,
.footer-right {
  display: flex;
  align-items: center;
  gap: 15px;
}

.footer-center a,
.footer-right a {
  color: #fff;
  text-decoration: none;
  transition: opacity 0.2s ease;
}

.footer-center a:hover,
.footer-right a:hover {
  opacity: 0.7;
}

.footer-right .social-icon img {
  width: 28px;
  height: 28px;
}

/* Responsive for mobile */
@media (max-width: 768px) {
  .footer-container {
    flex-direction: column;
    text-align: center;
  }
  .footer-left,
  .footer-center,
  .footer-right {
    justify-content: center;
  }
}
</style>
