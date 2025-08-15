<script setup lang="ts">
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
      <div
        class="bg-slate-50 shadow"
        v-for="item in data?.recipes"
        :key="item.id"
      >
        <div class="relative">
          <NuxtImg :src="item.image" :alt="item.name" />
          <div class="px-6 pt-1 pb-6">
            <h1 class="py-3 text-xl font-semibold">{{ item.name }}</h1>
            <div class="mb-3 flex gap-8">
              <div class="flex items-center justify-center gap-1">
                <Icon
                  name="material-symbols:info-outline"
                  class="text-lg text-orange-400"
                />
                <p>{{ item.prepTimeMinutes }}</p>
              </div>
              <div class="flex items-center justify-center gap-1">
                <Icon
                  name="material-symbols:shift-outline-rounded"
                  class="text-lg text-orange-400"
                />
                <p>{{ item.caloriesPerServing }}</p>
              </div>
              <div class="flex items-center justify-center gap-1">
                <Icon
                  name="material-symbols:kid-star"
                  class="text-lg text-orange-400"
                />
                <p>{{ item.rating }}</p>
                <p class="text-slate-500">({{ item.reviewCount }})</p>
              </div>
            </div>
            <NuxtLink
              :href="`${item.id}`"
              class="rounded bg-orange-400 px-4 py-1 font-semibold text-white"
            >
              View
            </NuxtLink>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
