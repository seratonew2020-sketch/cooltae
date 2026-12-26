<script setup>
import { computed, onMounted, ref } from 'vue'
import { useTheme } from 'vuetify'

const THEME_STORAGE_KEY = 'app-theme'
const theme = useTheme()
const counter = ref(0)

const isDark = computed(() => theme.global.current.value.dark)

function applyTheme(themeName) {
  try {
    theme.global.name.value = themeName
    localStorage.setItem(THEME_STORAGE_KEY, themeName)
  } catch (error) {
    console.error('Failed to persist theme preference:', error)
  }
}

function toggleTheme() {
  applyTheme(isDark.value ? 'light' : 'dark')
}

onMounted(() => {
  try {
    const savedTheme = localStorage.getItem(THEME_STORAGE_KEY)
    if (savedTheme === 'light' || savedTheme === 'dark') {
      theme.global.name.value = savedTheme
    }
  } catch (error) {
    console.error('Failed to read saved theme preference:', error)
  }
})
</script>

<template>
  <v-app>
    <v-app-bar color="primary" elevation="2">
      <v-app-bar-title>
        <v-icon icon="mdi-vuetify" class="mr-2" />
        Vue 3 + Vite + Vuetify 3
      </v-app-bar-title>

      <v-spacer />

      <v-btn
        :prepend-icon="isDark ? 'mdi-weather-sunny' : 'mdi-weather-night'"
        variant="tonal"
        @click="toggleTheme"
      >
        {{ isDark ? 'Light Mode' : 'Dark Mode' }}
      </v-btn>
    </v-app-bar>

    <v-main>
      <v-container class="py-10" max-width="720">
        <v-card elevation="4" rounded="lg">
          <v-card-item>
            <template #prepend>
              <v-avatar color="primary" variant="tonal" size="48">
                <v-icon icon="mdi-rocket-launch" size="28" />
              </v-avatar>
            </template>

            <v-card-title class="text-h5 font-weight-bold">
              ยินดีต้อนรับสู่ Vue 3 + Vuetify 3
            </v-card-title>
            <v-card-subtitle>
              สร้างด้วย Composition API (&lt;script setup&gt;) และ Vite
            </v-card-subtitle>
          </v-card-item>

          <v-divider />

          <v-card-text class="py-6">
            <p class="text-body-1 mb-4">
              โปรเจกต์นี้ตั้งค่า <strong>Vuetify Auto-Import</strong>,
              <strong>Material Design Icons (@mdi/font)</strong> และระบบสลับ
              <strong>Light / Dark Theme</strong> พร้อมใช้งานทันที
            </p>

            <v-chip
              :color="isDark ? 'secondary' : 'primary'"
              prepend-icon="mdi-palette"
              variant="flat"
            >
              ธีมปัจจุบัน: {{ isDark ? 'Dark' : 'Light' }}
            </v-chip>
          </v-card-text>

          <v-divider />

          <v-card-actions class="pa-4">
            <v-btn
              color="primary"
              prepend-icon="mdi-plus"
              variant="elevated"
              @click="counter++"
            >
              คลิกนับจำนวน: {{ counter }}
            </v-btn>

            <v-btn
              color="error"
              prepend-icon="mdi-refresh"
              variant="text"
              :disabled="counter === 0"
              @click="counter = 0"
            >
              รีเซ็ต
            </v-btn>

            <v-spacer />

            <v-btn
              color="secondary"
              :prepend-icon="isDark ? 'mdi-weather-sunny' : 'mdi-weather-night'"
              variant="outlined"
              @click="toggleTheme"
            >
              สลับธีม
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-container>
    </v-main>
  </v-app>
</template>
