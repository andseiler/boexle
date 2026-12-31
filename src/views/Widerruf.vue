<template>
  <div class="container mx-auto px-4 py-16 max-w-screen-sm">
    <h1 class="text-3xl font-bold mb-4">{{ $t('Vertrag widerrufen') }}</h1>
    <p v-if="sent" class="font-bold text-primary-600">
      {{ $t('Dein Widerruf wurde übermittelt. Du bekommst eine Eingangsbestätigung per E-Mail.') }}
    </p>
    <form v-else @submit.prevent="submit" novalidate>
      <p class="mb-4">
        {{ $t('Hier kannst du deine Bestellung innerhalb der Widerrufsfrist widerrufen. Gründe musst du nicht angeben.') }}
        <a href="/agb#widerrufsrecht" class="underline hover:text-primary-500">{{ $t('Widerrufsrecht') }}</a>
      </p>
      <div class="form-group w-full mb-4">
        <label for="withdrawName" class="form-label">{{ $t('Name:') }}</label>
        <input id="withdrawName" type="text" v-model="name" :class="['form-input', {error: validate && !name.trim()}]" :placeholder="$t('Dein Name')"/>
        <span v-if="validate && !name.trim()" class="text-red-500 text-sm pl-1">{{ $t('Name ist ein Pflichtfeld') }}</span>
      </div>
      <div class="form-group w-full mb-4">
        <label for="withdrawEmail" class="form-label">{{ $t('E-Mail:') }}</label>
        <input id="withdrawEmail" type="email" v-model="email" :class="['form-input', {error: validate && !validEmail}]" :placeholder="$t('Deine E-Mail')"/>
        <span v-if="validate && !validEmail" class="text-red-500 text-sm pl-1">{{ $t('Bitte eine gültige E-Mail-Adresse eingeben') }}</span>
      </div>
      <div class="form-group w-full mb-4">
        <label for="withdrawOrder" class="form-label">{{ $t('Welche Bestellung?') }}</label>
        <textarea id="withdrawOrder" rows="3" v-model="order" :class="['form-input', {error: validate && !order.trim()}]" :placeholder="$t('z. B. Bestelldatum, Farbe und Menge')"></textarea>
        <span v-if="validate && !order.trim()" class="text-red-500 text-sm pl-1">{{ $t('Bitte gib an, um welche Bestellung es geht') }}</span>
      </div>
      <button type="submit" :disabled="sending" class="gradient-button w-full py-3 text-lg">{{ $t('Widerruf bestätigen') }}</button>
      <p v-if="failed" class="font-bold mt-2 text-red-500">
        {{ $t('Der Widerruf konnte nicht gesendet werden. Bitte schreib uns stattdessen eine E-Mail:') }}
        <a href="mailto:mail@pocketledge.de" class="underline">mail@pocketledge.de</a>
      </p>
    </form>
  </div>
</template>

<script setup lang="ts">
import {computed, ref} from "vue";

const name = ref('');
const email = ref('');
const order = ref('');
const validate = ref(false);
const sending = ref(false);
const sent = ref(false);
const failed = ref(false);

const validEmail = computed(() => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value));

const submit = async () => {
  if (sending.value) return;
  validate.value = true;
  failed.value = false;
  if (!name.value.trim() || !validEmail.value || !order.value.trim()) return;

  sending.value = true;
  try {
    const response = await fetch('/.netlify/functions/sendTelegramMessage', {
      method: 'POST',
      headers: {'Content-Type': 'application/json'},
      body: JSON.stringify({
        message: `WIDERRUF:\nName: ${name.value}\nE-Mail: ${email.value}\nBestellung: ${order.value}\nBitte Eingang per E-Mail bestätigen.`
      })
    });
    sent.value = response.ok;
    failed.value = !response.ok;
  } catch (error) {
    failed.value = true;
  } finally {
    sending.value = false;
  }
};
</script>
