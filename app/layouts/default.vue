<script setup lang="ts">
import Navbar from "../component/Navbar.vue";
</script>

<template>
  <Navbar />
  <div class="px-80 pt-35">
    <slot />
  </div>
</template>
