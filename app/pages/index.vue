<script setup lang="ts">
import { NuxtImg } from "#components";
import RecipesList from "~/component/recipes/RecipesList.vue";
</script>

<template>
  <div class="">
    <div class="relative mx-auto">
      <NuxtImg
        src="/images/hero_image.png"
        class="w-full rounded-2xl object-cover"
      />
    </div>
  </div>

  <RecipesList />
</template>
