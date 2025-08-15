<script setup lang="ts">
import RecipeCard from "./RecipeCard.vue";
import SearchForm from "./SearchForm.vue";
import type { Recipes } from "~/types/recipesType";
const { data } = await useLazyAsyncData<Recipes>("recipes", () =>
  $fetch<Recipes>("https://dummyjson.com/recipes"),
);
</script>

<template>
  <div class="mt-20">
    <div class="flex items-center justify-between">
      <h1 class="text-4xl font-bold">Recipe List</h1>
      <SearchForm />
    </div>
    <div class="mt-10 grid grid-cols-3 gap-5">
      <RecipeCard v-for="item in data?.recipes" :data="item" />
    </div>
  </div>
</template>
