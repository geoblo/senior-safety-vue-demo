<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>A simple check before you send money</h1>
    <p>Short, plain steps for checking a photo someone sent you.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>If money is involved, talk to someone you trust first.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
