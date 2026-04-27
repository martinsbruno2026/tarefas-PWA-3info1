<!-- src/components/InstallButton.vue -->
<template>
  <div v-if="showInstallButton" class="install-container">
    <button 
      class="install-btn"
      @click="installPWA"
      aria-label="Instalar o Gerenciador de Tarefas na tela inicial"
    >
      <span class="icon">📱</span>
      Instalar App
    </button>

    <p class="hint" v-if="justInstalled">
      Instalado! Abra pela tela inicial 😊
    </p>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const showInstallButton = ref(false)
const deferredPrompt = ref(null)
const justInstalled = ref(false)

let installHandler = null

onMounted(() => {
  // Listener para o evento que indica que a PWA pode ser instalada
  const handleBeforeInstallPrompt = (e) => {
    // Impede o mini-bar padrão do Chrome (para mostrar o nosso botão)
    e.preventDefault()
    deferredPrompt.value = e
    showInstallButton.value = true
  }

  window.addEventListener('beforeinstallprompt', handleBeforeInstallPrompt)

  // Quando o usuário realmente instala (opcional – melhora UX)
  const handleAppInstalled = () => {
    showInstallButton.value = false
    justInstalled.value = true
    deferredPrompt.value = null
    // Pode esconder a mensagem após alguns segundos
    setTimeout(() => {
      justInstalled.value = false
    }, 5000)
  }

  window.addEventListener('appinstalled', handleAppInstalled)

  // Guarda referências para remover depois
  installHandler = handleBeforeInstallPrompt
})

onUnmounted(() => {
  if (installHandler) {
    window.removeEventListener('beforeinstallprompt', installHandler)
  }
  window.removeEventListener('appinstalled', () => {})
})

const installPWA = async () => {
  if (!deferredPrompt.value) return

  // Mostra o prompt nativo de instalação
  deferredPrompt.value.prompt()

  // Aguarda a escolha do usuário
  const { outcome } = await deferredPrompt.value.userChoice

  if (outcome === 'accepted') {
    console.log('Usuário instalou o app!')
  } else {
    console.log('Usuário recusou a instalação')
  }

  // Limpa após uso (só pode ser usado uma vez)
  deferredPrompt.value = null
  showInstallButton.value = false
}

window.addEventListener('beforeinstallprompt', (e) => {
  console.log('beforeinstallprompt FIRED!', e);
  e.preventDefault();
  deferredPrompt.value = e;
  showInstallButton.value = true;
});

window.addEventListener('appinstalled', () => {
  console.log('App foi instalada com sucesso!');
});
</script>

<style scoped>
.install-container {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 1000;
  text-align: center;
}

.install-btn {
  background: #4f46e5;           /* indigo-600 */
  color: white;
  border: none;
  padding: 14px 28px;
  font-size: 1.1rem;
  font-weight: 600;
  border-radius: 9999px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 12px;
  box-shadow: 0 10px 25px rgba(79, 70, 229, 0.4);
  transition: all 0.3s ease;
}

.install-btn:hover {
  background: #4338ca;           /* indigo-700 */
  transform: translateY(-3px);
  box-shadow: 0 15px 35px rgba(79, 70, 229, 0.5);
}

.install-btn .icon {
  font-size: 1.4rem;
}

.hint {
  margin-top: 12px;
  font-size: 0.9rem;
  color: #6b7280;
  background: rgba(255,255,255,0.1);
  padding: 8px 16px;
  border-radius: 12px;
}

@media (max-width: 480px) {
  .install-btn {
    padding: 12px 24px;
    font-size: 1rem;
  }
}
</style>

