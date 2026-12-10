<script setup>
// Favicon préfixé par le baseURL (sinon 404 quand le site est en sous-dossier)
useHead({ link: [{ rel: 'icon', type: 'image/svg+xml', href: asset('/favicon.svg') }, { rel: 'icon', sizes: 'any', href: asset('/favicon.ico') }] })
</script>

<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
