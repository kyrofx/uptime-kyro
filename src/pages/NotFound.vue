<template>
    <main class="kn-auth kn-auth-wide">
        <section class="kn-auth-panel">
            <div class="kn-brand">
                <BrandMark />
                {{ $t("Status") }}
            </div>
            <h1 class="kn-h2">{{ $t("Page Not Found") }}</h1>
            <p class="kn-muted">{{ $t("The resource is no longer available.") }}</p>
            <router-link class="kn-link" to="/">{{ $t("Go back to home page.") }}</router-link>
        </section>
    </main>
</template>

<script setup>
import BrandMark from "../components/BrandMark.vue";
</script>
