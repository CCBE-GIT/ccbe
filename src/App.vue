<template>
  <div id="app">
    <router-view></router-view> <!-- This is where routed components will be shown -->
    <CookieConsent /> 
    <AccessibilityTools />
  </div>
</template>

<script>
import CookieConsent from '@/components/CookieConsent.vue';
import AccessibilityTools from '@/components/AccessibilityTools.vue';

export default {
  name: 'App',
  components: { CookieConsent, AccessibilityTools }

}
</script>
