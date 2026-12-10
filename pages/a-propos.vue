<template>
  <!-- Ancienne adresse : redirige vers /notre-equipe -->
  <div class="container-x py-24 text-center">
    <p class="text-brand-mid">Cette page a déménagé : <NuxtLink to="/notre-equipe" class="link-arrow">Notre équipe</NuxtLink></p>
  </div>
</template>

<script setup>
useHead({
  meta: [
    { name: 'robots', content: 'noindex' },
  ],
  link: [{ rel: 'canonical', href: 'https://pyrovigil.fr/notre-equipe' }],
})
if (import.meta.client) navigateTo('/notre-equipe', { replace: true })
</script>
