<script setup>
import AppHeader from './components/AppHeader.vue';
import OfflineBanner from './components/OfflineBanner.vue';
import InstallButton from './components/InstallButton.vue';
import UpdatePrompt from './components/UpdatePrompt.vue';
</script>

<<template>
  <OfflineBanner />
  <AppHeader />
  <InstallButton />
  <main>
    <router-view />
  </main>
   <UpdatePrompt />
</template>





<style scoped>
main {
  padding-bottom: 40px;
}
</style>

<style scoped>
main {
  padding-bottom: 40px;
}


header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style>
