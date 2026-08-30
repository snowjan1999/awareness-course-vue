<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>The fake profile in your inbox</h1>
    <p>Phishing often comes from a profile with a stolen face. Staff can check it.</p>
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Report suspicious profiles to your security team.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
