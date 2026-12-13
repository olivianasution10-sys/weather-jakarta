<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Weather Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <section class="hero">
        <div class="sun">☀️</div>
        <p class="eyebrow">PRAKIRAAN CUACA PER JAM</p>
        <h1>Jakarta</h1>
        <p class="description">Informasi temperatur dari Open-Meteo</p>
        <div v-if="dataCuaca.length" class="current-temp">
          {{ dataCuaca[currentIndex]?.temperature ?? '--' }}<span>°C</span>
        </div>
        <p class="muted">Temperatur pada jam pertama yang tersedia</p>
      </section>

      <div class="section-heading">
        <div>
          <h2>Data Temperatur</h2>
          <p>Waktu pengukuran dan suhu per jam</p>
        </div>
        <ion-button size="small" fill="outline" @click="ambilData" :disabled="loading">
          {{ loading ? 'Memuat...' : 'Perbarui' }}
        </ion-button>
      </div>

      <ion-card v-if="error" color="light">
        <ion-card-content>{{ error }}</ion-card-content>
      </ion-card>

      <ion-list v-if="dataCuaca.length" inset>
        <ion-item v-for="item in dataCuaca" :key="item.time">
          <ion-label>
            <h3>{{ formatWaktu(item.time) }}</h3>
            <p>{{ item.time }}</p>
          </ion-label>
          <ion-badge color="primary">{{ item.temperature }} °C</ion-badge>
        </ion-item>
      </ion-list>

      <div v-else-if="loading" class="empty">Sedang mengambil data cuaca...</div>
      <div v-else-if="!error" class="empty">Belum ada data untuk ditampilkan.</div>

      <p class="source">Sumber data: Open-Meteo API · Jakarta</p>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue';
import {
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonButton,
  IonCard, IonCardContent, IonList, IonItem, IonLabel, IonBadge
} from '@ionic/vue';

interface DataCuaca {
  time: string;
  temperature: number | null;
}

interface OpenMeteoResponse {
  hourly: {
    time: string[];
    temperature_2m: (number | null)[];
  };
}

const dataCuaca = ref<DataCuaca[]>([]);
const loading = ref(false);
const error = ref('');
const currentIndex = computed(() => 0);

const urlAPI =
  'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m&timezone=Asia%2FJakarta&forecast_days=1';

function formatWaktu(value: string): string {
  const [date, time] = value.split('T');
  return `${time} WIB · ${date}`;
}

async function ambilData(): Promise<void> {
  loading.value = true;
  error.value = '';

  try {
    const response = await fetch(urlAPI);
    if (!response.ok) throw new Error(`Server mengembalikan status ${response.status}`);

    const hasil = (await response.json()) as OpenMeteoResponse;
    const waktu = hasil.hourly.time;
    const suhu = hasil.hourly.temperature_2m;

    dataCuaca.value = waktu.map((jam, index) => ({
      time: jam,
      temperature: suhu[index]
    }));
  } catch (err) {
    error.value = 'Data tidak dapat dimuat. Periksa koneksi internet lalu tekan Perbarui.';
    console.error(err);
  } finally {
    loading.value = false;
  }
}

onMounted(ambilData);
</script>