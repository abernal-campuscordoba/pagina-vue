<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const city = ref({ name: 'Madrid', country: 'España', latitude: 40.4168, longitude: -3.7038 })
const favoriteCities = ref([])
const favoritesError = ref('')
const popularCities = [
  { name: 'Madrid', country: 'España', latitude: 40.4168, longitude: -3.7038 },
  { name: 'Barcelona', country: 'España', latitude: 41.3874, longitude: 2.1686 },
  { name: 'Sevilla', country: 'España', latitude: 37.3891, longitude: -5.9845 },
  { name: 'París', country: 'Francia', latitude: 48.8566, longitude: 2.3522 },
  { name: 'Ciudad de México', country: 'México', latitude: 19.4326, longitude: -99.1332 },
  { name: 'Tokio', country: 'Japón', latitude: 35.6762, longitude: 139.6503 },
]
const weather = ref(null)
const hourly = ref([])
const daily = ref([])
const search = ref('')
const suggestions = ref([])
const searching = ref(false)
const searchError = ref('')
const loading = ref(true)
const error = ref('')
const unit = ref('C')
let suggestionTimer
let suggestionRequestId = 0

function cityKey(name) {
  return name.trim().normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLocaleLowerCase('es')
}

function sameCity(first, second) {
  return cityKey(first.name) === cityKey(second.name)
    || (first.latitude === second.latitude && first.longitude === second.longitude)
}

function readFavoriteCities() {
  try {
    const stored = JSON.parse(localStorage.getItem('cielo-favorite-cities') ?? '[]')
    if (!Array.isArray(stored)) throw new Error('El formato de favoritos no es válido.')

    return stored.reduce((cities, candidate) => {
      if (
        !candidate
        || typeof candidate.name !== 'string'
        || !candidate.name.trim()
        || !Number.isFinite(candidate.latitude)
        || !Number.isFinite(candidate.longitude)
      ) return cities

      const location = {
        name: candidate.name.trim(),
        country: typeof candidate.country === 'string' ? candidate.country : '',
        latitude: candidate.latitude,
        longitude: candidate.longitude,
      }
      if (!cities.some((savedCity) => sameCity(savedCity, location))) cities.push(location)
      return cities
    }, [])
  } catch (caughtError) {
    favoritesError.value = caughtError instanceof Error
      ? `No se pudieron cargar los favoritos: ${caughtError.message}`
      : 'No se pudieron cargar los favoritos.'
    return []
  }
}

favoriteCities.value = readFavoriteCities()

const isFavorite = computed(() => favoriteCities.value.some((favorite) => sameCity(favorite, city.value)))

watch(favoriteCities, (cities) => {
  try {
    localStorage.setItem('cielo-favorite-cities', JSON.stringify(cities))
    favoritesError.value = ''
  } catch (caughtError) {
    favoritesError.value = caughtError instanceof Error
      ? `No se pudieron guardar los favoritos: ${caughtError.message}`
      : 'No se pudieron guardar los favoritos.'
  }
}, { deep: true })

const conditionFor = (code) => {
  if (code === 0) return { label: 'Despejado', icon: '☀️' }
  if (code === 1) return { label: 'Mayormente despejado', icon: '🌤️' }
  if (code === 2) return { label: 'Parcialmente nublado', icon: '⛅' }
  if (code === 3) return { label: 'Nublado', icon: '☁️' }
  if ([45, 48].includes(code)) return { label: 'Niebla', icon: '🌫️' }
  if ([51, 53, 55, 56, 57].includes(code)) return { label: 'Llovizna', icon: '🌦️' }
  if ([61, 63, 65, 66, 67, 80, 81, 82].includes(code)) return { label: 'Lluvia', icon: '🌧️' }
  if ([71, 73, 75, 77, 85, 86].includes(code)) return { label: 'Nieve', icon: '🌨️' }
  if ([95, 96, 99].includes(code)) return { label: 'Tormenta', icon: '⛈️' }
  return { label: 'Variable', icon: '🌤️' }
}

const todayLabel = computed(() =>
  new Intl.DateTimeFormat('es-ES', { weekday: 'long', day: 'numeric', month: 'long' }).format(new Date()),
)
const displayTemperature = (value) => {
  if (value == null) return '--'
  return Math.round(unit.value === 'F' ? (value * 9) / 5 + 32 : value)
}
const temperatureUnit = computed(() => `°${unit.value}`)
const currentCondition = computed(() => conditionFor(weather.value?.weather_code ?? 1))
const windDirection = computed(() => {
  const directions = ['N', 'NE', 'E', 'SE', 'S', 'SO', 'O', 'NO']
  return directions[Math.round((weather.value?.wind_direction_10m ?? 0) / 45) % 8]
})
const hourlyForecast = computed(() => hourly.value.slice(0, 8))
const weekForecast = computed(() => daily.value.slice(0, 7))

function formatHour(value) {
  return new Intl.DateTimeFormat('es-ES', { hour: '2-digit', minute: '2-digit' }).format(new Date(value))
}

function formatDay(value, index) {
  if (index === 0) return 'Hoy'
  return new Intl.DateTimeFormat('es-ES', { weekday: 'short' }).format(new Date(`${value}T12:00:00`))
}

function formatShortDate(value) {
  return new Intl.DateTimeFormat('es-ES', { day: 'numeric', month: 'short' }).format(new Date(`${value}T12:00:00`))
}

function temperatureRange(day) {
  const lowest = daily.value[0]?.min ?? day.min
  const highest = daily.value[0]?.max ?? day.max
  const span = Math.max(1, highest - lowest)
  return {
    left: `${Math.min(100, Math.max(0, ((day.min - lowest) / span) * 100))}%`,
    width: `${Math.max(20, Math.min(100, ((day.max - day.min) / span) * 100))}%`,
  }
}

watch(search, (value) => {
  clearTimeout(suggestionTimer)
  const query = value.trim()
  suggestions.value = []
  searchError.value = ''

  if (query.length < 2) {
    searching.value = false
    suggestionRequestId += 1
    return
  }

  searching.value = true
  const requestId = ++suggestionRequestId
  suggestionTimer = setTimeout(async () => {
    try {
      const params = new URLSearchParams({ name: query, count: '6', language: 'es', format: 'json' })
      const response = await fetch(`https://geocoding-api.open-meteo.com/v1/search?${params}`)
      if (!response.ok) throw new Error('No se pudieron cargar las ciudades.')
      const data = await response.json()
      if (requestId !== suggestionRequestId) return
      suggestions.value = data.results ?? []
      if (!suggestions.value.length) searchError.value = `No encontramos "${query}".`
    } catch (caughtError) {
      if (requestId !== suggestionRequestId) return
      searchError.value = caughtError instanceof Error ? caughtError.message : 'No se pudieron cargar las ciudades.'
    } finally {
      if (requestId === suggestionRequestId) searching.value = false
    }
  }, 300)
})

onBeforeUnmount(() => clearTimeout(suggestionTimer))

async function loadWeather(location) {
  loading.value = true
  error.value = ''
  try {
    const params = new URLSearchParams({
      latitude: location.latitude,
      longitude: location.longitude,
      current: 'temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,wind_speed_10m,wind_direction_10m',
      hourly: 'temperature_2m,precipitation_probability,weather_code',
      daily: 'weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max,sunrise,sunset',
      timezone: 'auto',
      forecast_days: '7',
    })
    const response = await fetch(`https://api.open-meteo.com/v1/forecast?${params}`)
    if (!response.ok) throw new Error('No se pudieron cargar los datos meteorológicos.')
    const data = await response.json()
    const currentHour = data.hourly.time.findIndex((time) => time >= data.current.time)
    weather.value = data.current
    hourly.value = data.hourly.time.slice(currentHour, currentHour + 8).map((time, index) => ({
      time,
      temperature: data.hourly.temperature_2m[currentHour + index],
      precipitation: data.hourly.precipitation_probability[currentHour + index],
      code: data.hourly.weather_code[currentHour + index],
    }))
    daily.value = data.daily.time.map((date, index) => ({
      date,
      code: data.daily.weather_code[index],
      max: data.daily.temperature_2m_max[index],
      min: data.daily.temperature_2m_min[index],
      precipitation: data.daily.precipitation_probability_max[index],
      sunrise: data.daily.sunrise[index],
      sunset: data.daily.sunset[index],
    }))
    city.value = location
  } catch (caughtError) {
    error.value = caughtError instanceof Error ? caughtError.message : 'Ha ocurrido un error al consultar el tiempo.'
  } finally {
    loading.value = false
  }
}

async function selectCity(location) {
  suggestionRequestId += 1
  search.value = ''
  suggestions.value = []
  searchError.value = ''
  await loadWeather({
    name: location.name,
    country: location.country ?? '',
    latitude: location.latitude,
    longitude: location.longitude,
  })
}

function toggleFavorite() {
  if (isFavorite.value) {
    favoriteCities.value = favoriteCities.value.filter((favorite) => !sameCity(favorite, city.value))
    return
  }
  favoriteCities.value.push({ ...city.value })
}

function removeFavorite(location) {
  favoriteCities.value = favoriteCities.value.filter((favorite) => !sameCity(favorite, location))
}

async function searchCity() {
  const query = search.value.trim()
  if (!query) return
  if (suggestions.value.length) {
    await selectCity(suggestions.value[0])
    return
  }
  loading.value = true
  error.value = ''
  try {
    const params = new URLSearchParams({ name: query, count: '1', language: 'es', format: 'json' })
    const response = await fetch(`https://geocoding-api.open-meteo.com/v1/search?${params}`)
    if (!response.ok) throw new Error('No se pudo buscar la ciudad.')
    const data = await response.json()
    if (!data.results?.length) throw new Error(`No encontramos "${query}". Prueba con otra ciudad.`)
    await selectCity(data.results[0])
  } catch (caughtError) {
    error.value = caughtError instanceof Error ? caughtError.message : 'Ha ocurrido un error al buscar la ciudad.'
    loading.value = false
  }
}

onMounted(() => loadWeather(city.value))
</script>

<template>
  <div class="app-shell">
    <aside class="sidebar">
      <a class="brand" href="#" aria-label="Cielo, inicio">
        <span class="brand-mark">✳</span>
        <span>cielo<span class="brand-dot">.</span></span>
      </a>

      <div class="side-label">MENÚ</div>
      <nav class="navigation" aria-label="Navegación principal">
        <a class="nav-link active" href="#hoy"><span class="nav-icon">◉</span> Tiempo de hoy</a>
        <a class="nav-link" href="#pronostico"><span class="nav-icon">▤</span> Pronóstico</a>
      </nav>

      <div class="side-label saved-label">ELIGE UNA CIUDAD</div>
      <button
        v-for="popularCity in popularCities"
        :key="popularCity.name"
        class="saved-city"
        :class="{ selected: city.name === popularCity.name }"
        :aria-pressed="city.name === popularCity.name"
        type="button"
        @click="selectCity(popularCity)"
      >
        <span class="city-pin">●</span>
        <span class="saved-city-name">{{ popularCity.name }}</span>
        <span v-if="city.name === popularCity.name && weather" class="saved-city-temp">{{ displayTemperature(weather.temperature_2m) }}°</span>
      </button>
      <p class="sidebar-note">Busca cualquier ciudad del mundo para consultar su tiempo.</p>

      <div class="sidebar-bottom">
        <div class="mini-weather">☀️</div>
        <p>Un buen día empieza<br />sabiendo qué esperar.</p>
        <span>LOS DÍAS CLAROS</span>
      </div>
      <div class="sidebar-credit">Datos meteorológicos por <strong>Open-Meteo</strong></div>
    </aside>

    <main class="main-content">
      <header class="topbar">
        <div class="breadcrumb"><span>MI ESPACIO</span><span class="breadcrumb-slash">/</span><strong>El tiempo</strong></div>
        <div class="search-wrap">
          <form class="search-form" role="search" @submit.prevent="searchCity">
            <span class="search-icon" aria-hidden="true">⌕</span>
            <input
              v-model="search"
              type="search"
              placeholder="Buscar ciudad..."
              aria-label="Buscar ciudad"
              aria-autocomplete="list"
              aria-controls="city-options"
              :aria-expanded="search.trim().length > 1"
              @keydown.esc="search = ''"
            />
            <kbd>↵</kbd>
          </form>
          <div v-if="search.trim().length > 1" id="city-options" class="city-results" role="listbox" aria-label="Ciudades disponibles">
            <p v-if="searching" class="city-message">Buscando ciudades…</p>
            <p v-else-if="searchError" class="city-message">{{ searchError }}</p>
            <button
              v-for="option in suggestions"
              :key="`${option.id}-${option.latitude}-${option.longitude}`"
              class="city-option"
              type="button"
              role="option"
              :aria-selected="city.name === option.name && city.country === option.country"
              @click="selectCity(option)"
            >
              <span class="option-pin">⌖</span>
              <span class="option-copy">
                <strong>{{ option.name }}</strong>
                <small>{{ [option.admin1, option.country].filter(Boolean).join(', ') }}</small>
              </span>
              <span class="option-arrow">↗</span>
            </button>
          </div>
        </div>
        <div class="unit-toggle" aria-label="Unidad de temperatura">
          <button :class="{ chosen: unit === 'C' }" type="button" aria-label="Mostrar Celsius" @click="unit = 'C'">°C</button>
          <button :class="{ chosen: unit === 'F' }" type="button" aria-label="Mostrar Fahrenheit" @click="unit = 'F'">°F</button>
        </div>
      </header>

      <div class="dashboard">
        <section id="hoy" class="greeting-row">
          <div>
            <p class="eyebrow">{{ todayLabel }}</p>
            <h1>El cielo de <span>{{ city.name }}</span><span class="title-period">.</span></h1>
            <p class="intro">Todo lo que necesitas saber antes de salir.</p>
          </div>
          <div class="location-actions">
            <div class="location-chip"><span>⌖</span>{{ city.name }}<span v-if="city.country" class="country">{{ city.country }}</span></div>
            <button
              class="favorite-toggle"
              :class="{ 'is-favorite': isFavorite }"
              type="button"
              :aria-pressed="isFavorite"
              :aria-label="isFavorite ? `Quitar ${city.name} de favoritos` : `Añadir ${city.name} a favoritos`"
              :disabled="loading"
              @click="toggleFavorite"
            >
              <span aria-hidden="true">{{ isFavorite ? '★' : '☆' }}</span>
              {{ isFavorite ? 'En favoritos' : 'Añadir favorito' }}
            </button>
          </div>
        </section>

        <section class="favorites-section" aria-labelledby="favorites-title">
          <div class="favorites-heading">
            <div><p class="eyebrow">TUS CIUDADES</p><h2 id="favorites-title">Favoritos</h2></div>
            <span class="favorites-count">{{ favoriteCities.length }}</span>
          </div>
          <p v-if="favoritesError" class="favorites-error" role="alert">{{ favoritesError }}</p>
          <p v-else-if="!favoriteCities.length" class="favorites-empty">Guarda una ciudad para tener su clima a mano.</p>
          <div v-else class="favorites-list">
            <div v-for="favorite in favoriteCities" :key="`${favorite.latitude},${favorite.longitude}`" class="favorite-item">
              <button
                class="favorite-city"
                type="button"
                :aria-current="sameCity(city, favorite) ? 'location' : undefined"
                @click="selectCity(favorite)"
              >
                <span class="favorite-star" aria-hidden="true">★</span>
                <span class="favorite-city-copy">
                  <strong>{{ favorite.name }}</strong>
                  <small>{{ favorite.country || 'Ciudad guardada' }}</small>
                </span>
                <span v-if="sameCity(city, favorite) && weather" class="favorite-temperature">
                  {{ displayTemperature(weather.temperature_2m) }}°
                </span>
              </button>
              <button
                class="favorite-remove"
                type="button"
                :aria-label="`Eliminar ${favorite.name} de favoritos`"
                @click="removeFavorite(favorite)"
              >×</button>
            </div>
          </div>
        </section>

        <p v-if="error" class="error-banner" role="alert">{{ error }}</p>

        <section class="overview-grid" aria-label="Tiempo actual">
          <article class="current-card">
            <div class="card-topline">
              <span class="card-kicker"><span class="live-dot"></span> AHORA MISMO</span>
              <span v-if="weather" class="updated-label">Actualizado {{ formatHour(weather.time) }}</span>
            </div>
            <div class="current-main">
              <div class="current-copy">
                <p class="current-condition">{{ loading ? 'Consultando el cielo…' : currentCondition.label }}</p>
                <div class="temperature">{{ loading ? '—' : displayTemperature(weather?.temperature_2m) }}<span>{{ temperatureUnit }}</span></div>
                <p class="feels-like">Sensación térmica <strong>{{ loading ? '—' : `${displayTemperature(weather?.apparent_temperature)}${temperatureUnit}` }}</strong></p>
              </div>
              <div class="weather-art" :class="{ 'weather-art-night': weather?.is_day === 0 }" aria-hidden="true">
                <span class="sun-halo"></span>
                <span class="sun-core">{{ currentCondition.icon }}</span>
                <span class="cloud cloud-back"></span>
                <span class="cloud cloud-front"></span>
                <span class="sparkle sparkle-one">✦</span>
                <span class="sparkle sparkle-two">·</span>
              </div>
            </div>
            <div class="current-footer">
              <span>Máx. <strong>{{ loading ? '—' : `${displayTemperature(daily[0]?.max)}${temperatureUnit}` }}</strong></span>
              <i></i>
              <span>Mín. <strong>{{ loading ? '—' : `${displayTemperature(daily[0]?.min)}${temperatureUnit}` }}</strong></span>
              <span class="footer-condition">{{ currentCondition.label }}</span>
            </div>
          </article>

          <article class="details-card">
            <div class="section-heading">
              <div><p class="eyebrow">LAS CONDICIONES</p><h2>En detalle</h2></div>
              <span class="detail-spark">✳</span>
            </div>
            <div class="detail-list">
              <div class="detail-item">
                <span class="detail-icon humidity">◌</span><span class="detail-name">Humedad</span>
                <strong>{{ loading ? '—' : `${weather?.relative_humidity_2m}%` }}</strong>
                <span class="detail-caption">en el ambiente</span>
              </div>
              <div class="detail-item">
                <span class="detail-icon wind">↗</span><span class="detail-name">Viento</span>
                <strong>{{ loading ? '—' : `${Math.round(weather?.wind_speed_10m)} km/h` }}</strong>
                <span class="detail-caption">{{ windDirection }} · suave</span>
              </div>
              <div class="detail-item">
                <span class="detail-icon rain">⌁</span><span class="detail-name">Lluvia</span>
                <strong>{{ loading ? '—' : `${daily[0]?.precipitation ?? 0}%` }}</strong>
                <span class="detail-caption">probabilidad hoy</span>
              </div>
              <div class="detail-item">
                <span class="detail-icon sun">◷</span><span class="detail-name">Amanecer</span>
                <strong>{{ loading ? '—' : formatHour(daily[0]?.sunrise) }}</strong>
                <span class="detail-caption">Atardecer {{ loading ? '—' : formatHour(daily[0]?.sunset) }}</span>
              </div>
            </div>
          </article>
        </section>

        <section class="forecast-card hourly-card" aria-labelledby="hourly-title">
          <div class="section-heading forecast-heading">
            <div><p class="eyebrow">LAS PRÓXIMAS HORAS</p><h2 id="hourly-title">El día, hora a hora</h2></div>
            <span class="section-aside">Probabilidad de lluvia <span class="rain-key"></span></span>
          </div>
          <div v-if="loading" class="loading-line">Cargando el pronóstico…</div>
          <div v-else class="hourly-list">
            <div v-for="(hour, index) in hourlyForecast" :key="hour.time" class="hour-item" :class="{ 'hour-current': index === 0 }">
              <span class="hour-time">{{ index === 0 ? 'Ahora' : formatHour(hour.time) }}</span>
              <span class="hour-icon">{{ conditionFor(hour.code).icon }}</span>
              <strong class="hour-temp">{{ displayTemperature(hour.temperature) }}°</strong>
              <span class="hour-rain"><span class="rain-key"></span>{{ hour.precipitation ?? 0 }}%</span>
            </div>
          </div>
        </section>

        <section id="pronostico" class="forecast-card week-card" aria-labelledby="week-title">
          <div class="section-heading forecast-heading">
            <div><p class="eyebrow">MIRA UN POCO MÁS ALLÁ</p><h2 id="week-title">Los próximos días</h2></div>
            <span class="week-note">Una semana para planear con calma <span>↗</span></span>
          </div>
          <div v-if="loading" class="loading-line">Preparando el pronóstico semanal…</div>
          <div v-else class="week-list">
            <div v-for="(day, index) in weekForecast" :key="day.date" class="week-row">
              <span class="week-day">{{ formatDay(day.date, index) }}</span>
              <span class="week-date">{{ formatShortDate(day.date) }}</span>
              <span class="week-icon">{{ conditionFor(day.code).icon }}</span>
              <span class="week-condition">{{ conditionFor(day.code).label }}</span>
              <span class="week-rain"><span class="rain-key"></span>{{ day.precipitation ?? 0 }}%</span>
              <span class="week-low">{{ displayTemperature(day.min) }}°</span>
              <div class="temp-track"><span :style="temperatureRange(day)"></span></div>
              <strong class="week-high">{{ displayTemperature(day.max) }}°</strong>
            </div>
          </div>
        </section>

        <footer class="page-footer"><span>EL TIEMPO, EN SU PUNTO.</span><span>Hecho para mirar al cielo <b>✳</b></span></footer>
      </div>
    </main>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap');

:root {
  font-family: 'DM Sans', sans-serif;
  color: #182b36;
  background: #f5f7f5;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-optical-sizing: auto;
  font-weight: 400;
}

* { box-sizing: border-box; }
body { margin: 0; min-width: 360px; min-height: 100vh; }
button, input { font: inherit; }
button { cursor: pointer; }
a { color: inherit; text-decoration: none; }
.app-shell { min-height: 100vh; }

.sidebar {
  position: fixed; inset: 0 auto 0 0; z-index: 2; display: flex; flex-direction: column;
  width: 246px; overflow-y: auto; padding: 34px 22px 22px; background: #fbfcfa; border-right: 1px solid #e8eeea;
}
.brand { display: flex; align-items: center; gap: 10px; margin: 0 0 58px 8px; color: #173c36; font: 800 24px Manrope, sans-serif; letter-spacing: -1.5px; }
.brand-mark { display: grid; width: 34px; height: 34px; place-items: center; border-radius: 12px; background: #d7eee3; color: #29795e; font-size: 23px; }
.brand-dot, .title-period { color: #e39d56; }
.side-label, .eyebrow { color: #87958f; font-size: 10px; font-weight: 700; letter-spacing: 1.35px; }
.side-label { margin: 0 0 13px 10px; }
.navigation { display: grid; gap: 7px; }
.nav-link { display: flex; align-items: center; gap: 13px; padding: 12px 13px; border-radius: 10px; color: #74837d; font-size: 13px; font-weight: 600; transition: .2s ease; }
.nav-link:hover, .nav-link.active { background: #eaf4ee; color: #28694f; }
.nav-icon { width: 18px; font-size: 17px; text-align: center; }
.saved-label { margin-top: 32px; }
.saved-city { display: flex; align-items: center; gap: 10px; width: 100%; padding: 10px 11px; border: 0; border-radius: 10px; background: transparent; color: #394b44; text-align: left; }
.saved-city:hover, .saved-city.selected { background: #f0f5f1; }
.city-pin { color: #69a785; font-size: 10px; }
.saved-city-name { flex: 1; font-size: 12px; font-weight: 600; }
.saved-city-temp { color: #52665c; font-size: 13px; }
.sidebar-note { max-width: 180px; margin: 12px 8px; color: #98a39e; font-size: 11px; line-height: 1.65; }
.sidebar-bottom { margin-top: auto; padding: 20px 16px 18px; border-radius: 14px; background: #f2f7f1; }
.mini-weather { margin-bottom: 12px; font-size: 23px; }
.sidebar-bottom p { margin: 0 0 14px; color: #4a6254; font: 600 13px/1.6 Manrope, sans-serif; }
.sidebar-bottom > span { color: #97a79b; font-size: 8px; font-weight: 700; letter-spacing: 1.2px; }
.sidebar-credit { margin: 16px 4px 0; color: #9aa59f; font-size: 9px; }
.sidebar-credit strong { color: #60766a; }

.main-content { min-height: 100vh; margin-left: 246px; }
.topbar { height: 74px; display: flex; align-items: center; gap: 20px; padding: 0 clamp(28px, 5vw, 72px); border-bottom: 1px solid #e8eeea; background: rgba(251, 252, 250, .85); }
.breadcrumb { display: flex; align-items: center; gap: 11px; white-space: nowrap; font-size: 12px; }
.breadcrumb > span:first-child { color: #9aa59f; font-size: 9px; font-weight: 700; letter-spacing: 1.1px; }
.breadcrumb-slash { color: #ccd4cf; }
.breadcrumb strong { color: #40564b; font-weight: 600; }
.search-wrap { position: relative; width: min(320px, 40vw); margin-left: auto; }
.search-form { display: flex; align-items: center; gap: 10px; width: 100%; height: 38px; padding: 0 11px; border: 1px solid #e5ebe6; border-radius: 9px; background: #fff; }
.search-icon { color: #82948a; font-size: 24px; line-height: 1; transform: rotate(-20deg); }
.search-form input { width: 100%; min-width: 0; border: 0; outline: 0; color: #34493e; background: transparent; font-size: 12px; }
.search-form input::placeholder { color: #a4aea8; }
kbd { padding: 2px 6px; border: 1px solid #e8eeea; border-radius: 4px; color: #a1aca5; font-size: 10px; }
.city-results { position: absolute; top: calc(100% + 8px); right: 0; left: 0; z-index: 5; overflow: hidden; margin: 0; padding: 5px; border: 1px solid #e5ebe6; border-radius: 11px; background: #fff; box-shadow: 0 12px 32px #18382b1a; }
.city-option { display: flex; align-items: center; gap: 10px; width: 100%; padding: 10px; border: 0; border-radius: 7px; color: #40564b; background: transparent; text-align: left; }
.city-option:hover, .city-option[aria-selected="true"] { background: #f0f6f1; }
.option-pin { display: grid; width: 27px; height: 27px; flex: 0 0 auto; place-items: center; border-radius: 8px; color: #5d9272; background: #eaf4ed; font-size: 17px; }
.option-copy { display: grid; flex: 1; gap: 2px; min-width: 0; }
.option-copy strong { overflow: hidden; color: #385044; font-size: 11px; font-weight: 600; text-overflow: ellipsis; white-space: nowrap; }
.option-copy small { overflow: hidden; color: #99a59d; font-size: 9px; text-overflow: ellipsis; white-space: nowrap; }
.option-arrow { color: #9bab9f; font-size: 13px; }
.city-message { margin: 0; padding: 13px 10px; color: #86958c; font-size: 11px; }
.unit-toggle { display: flex; padding: 3px; border: 1px solid #e5ebe6; border-radius: 8px; background: #fff; }
.unit-toggle button { width: 34px; height: 28px; border: 0; border-radius: 5px; color: #87958d; background: transparent; font-size: 11px; }
.unit-toggle button.chosen { color: #326d50; background: #eaf4ed; font-weight: 700; }

.dashboard { width: min(100%, 1170px); margin: 0 auto; padding: 42px clamp(28px, 5vw, 72px) 25px; }
.greeting-row { display: flex; align-items: flex-end; justify-content: space-between; gap: 20px; margin-bottom: 26px; }
.eyebrow { margin: 0 0 9px; }
h1, h2, p { margin-top: 0; }
h1 { margin-bottom: 7px; color: #193d35; font: 700 clamp(25px, 3vw, 34px)/1.2 Manrope, sans-serif; letter-spacing: -1.25px; }
h1 > span:first-child { color: #39765b; }
.intro { margin: 0; color: #84938b; font-size: 13px; }
.location-chip { display: flex; align-items: center; gap: 8px; margin-bottom: 5px; padding: 8px 11px; border: 1px solid #e6ece7; border-radius: 20px; background: #fbfcfa; color: #4b6255; font-size: 11px; font-weight: 600; white-space: nowrap; }
.location-chip > span:first-child { color: #70a887; font-size: 15px; }
.country { padding-left: 8px; border-left: 1px solid #e4e9e5; color: #9aa69e; font-size: 10px; font-weight: 400; }
.location-actions { display: flex; align-items: center; gap: 9px; }
.favorite-toggle { display: flex; align-items: center; gap: 6px; margin-bottom: 5px; padding: 8px 11px; border: 1px solid #e6ece7; border-radius: 20px; color: #5f7568; background: #fbfcfa; font-size: 10px; font-weight: 600; white-space: nowrap; }
.favorite-toggle:hover:not(:disabled) { border-color: #e7d8aa; background: #fffaf0; }
.favorite-toggle.is-favorite { border-color: #eadcae; color: #987437; background: #fff9e9; }
.favorite-toggle > span { color: #c29a4f; font-size: 15px; line-height: 1; }
.favorite-toggle:disabled { cursor: wait; opacity: .65; }
.favorites-section { margin-bottom: 18px; padding: 16px 19px; border: 1px solid #e8eeea; border-radius: 14px; background: #fcfdfb; }
.favorites-heading { display: flex; align-items: center; gap: 9px; margin-bottom: 11px; }
.favorites-heading .eyebrow { margin-bottom: 4px; font-size: 8px; }
.favorites-heading h2 { margin: 0; color: #24463a; font: 700 14px Manrope, sans-serif; letter-spacing: -.3px; }
.favorites-count { display: grid; width: 21px; height: 21px; place-items: center; border-radius: 50%; color: #648371; background: #edf4ee; font-size: 10px; font-weight: 700; }
.favorites-list { display: flex; flex-wrap: wrap; gap: 8px; }
.favorite-item { display: flex; align-items: stretch; min-width: 175px; max-width: 240px; flex: 1 1 175px; overflow: hidden; border: 1px solid #edf1ed; border-radius: 10px; background: #fff; }
.favorite-city { display: flex; align-items: center; gap: 9px; min-width: 0; flex: 1; padding: 9px 10px; border: 0; color: #40564b; background: transparent; text-align: left; }
.favorite-city:hover { background: #f5f8f4; }
.favorite-star { color: #c29a4f; font-size: 14px; }
.favorite-city-copy { display: grid; min-width: 0; flex: 1; gap: 2px; }
.favorite-city-copy strong, .favorite-city-copy small { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.favorite-city-copy strong { color: #385044; font-size: 11px; font-weight: 600; }
.favorite-city-copy small { color: #99a59d; font-size: 9px; }
.favorite-temperature { color: #52665c; font-size: 12px; }
.favorite-remove { width: 33px; flex: 0 0 auto; border: 0; border-left: 1px solid #edf1ed; color: #a0aaa4; background: transparent; font-size: 19px; }
.favorite-remove:hover { color: #a14d3b; background: #fff5f1; }
.favorites-empty { margin: 0; color: #8d9992; font-size: 11px; }
.favorites-error { margin: 0; color: #9c4a34; font-size: 11px; }
.favorite-toggle:focus-visible, .favorite-city:focus-visible, .favorite-remove:focus-visible { outline: 2px solid #77a88a; outline-offset: -2px; }
.error-banner { margin: 0 0 18px; padding: 11px 14px; border: 1px solid #f1d2c8; border-radius: 9px; color: #9c4a34; background: #fff5f1; font-size: 12px; }
.overview-grid { display: grid; grid-template-columns: minmax(0, 1.45fr) minmax(300px, .9fr); gap: 16px; }
.current-card { position: relative; min-height: 285px; overflow: hidden; padding: 23px 26px 0; border-radius: 16px; background: #e4f2e8; }
.card-topline { position: relative; z-index: 1; display: flex; justify-content: space-between; align-items: center; }
.card-kicker { display: flex; align-items: center; gap: 8px; color: #638672; font-size: 9px; font-weight: 700; letter-spacing: 1.2px; }
.live-dot { width: 6px; height: 6px; border-radius: 50%; background: #73ad83; box-shadow: 0 0 0 3px #d1e8d8; }
.updated-label { color: #91a99a; font-size: 10px; }
.current-main { position: relative; display: flex; align-items: center; min-height: 186px; }
.current-copy { position: relative; z-index: 1; padding-bottom: 2px; }
.current-condition { margin: 0 0 1px; color: #527564; font-size: 14px; font-weight: 500; }
.temperature { color: #183f36; font: 500 clamp(62px, 8vw, 91px)/1.05 Manrope, sans-serif; letter-spacing: -7px; }
.temperature > span { margin-left: 5px; color: #6d947e; font: 500 24px Manrope, sans-serif; letter-spacing: -1px; vertical-align: 24px; }
.feels-like { margin: 8px 0 0; color: #71917e; font-size: 11px; }
.feels-like strong { color: #476d57; font-weight: 600; }
.weather-art { position: absolute; top: 2px; right: 3%; width: 220px; height: 200px; }
.sun-halo { position: absolute; top: 14px; right: 22px; width: 147px; height: 147px; border-radius: 50%; background: #fae7ad; opacity: .43; }
.sun-core { position: absolute; top: 22px; right: 35px; display: grid; width: 118px; height: 118px; place-items: center; border-radius: 50%; background: linear-gradient(145deg, #f8d77f, #f4bc5d); box-shadow: 0 14px 35px #d7ae5c40; font-size: 55px; }
.cloud { position: absolute; z-index: 1; border-radius: 30px; background: #fff; }
.cloud::before, .cloud::after { position: absolute; content: ''; border-radius: 50%; background: inherit; }
.cloud-back { top: 104px; right: -2px; width: 112px; height: 30px; background: #d6e7dc; }
.cloud-back::before { top: -18px; left: 16px; width: 42px; height: 42px; }
.cloud-back::after { top: -13px; right: 14px; width: 34px; height: 34px; }
.cloud-front { top: 125px; right: 52px; width: 128px; height: 37px; box-shadow: 0 7px 16px #78927d1c; }
.cloud-front::before { top: -25px; left: 19px; width: 48px; height: 48px; }
.cloud-front::after { top: -17px; right: 18px; width: 38px; height: 38px; }
.sparkle { position: absolute; color: #fff; }
.sparkle-one { top: 26px; left: 14px; font-size: 16px; }
.sparkle-two { top: 74px; left: 42px; font-size: 31px; }
.weather-art-night .sun-core { background: linear-gradient(145deg, #a4b7df, #718ac1); }
.weather-art-night .sun-halo { background: #bbcae7; }
.current-footer { position: relative; z-index: 1; display: flex; align-items: center; gap: 10px; height: 46px; border-top: 1px solid #cfe2d4; color: #799382; font-size: 10px; }
.current-footer strong { color: #456b55; font-size: 11px; }
.current-footer > i { height: 12px; border-left: 1px solid #c7d9cc; }
.footer-condition { margin-left: auto; color: #698776; }

.details-card, .forecast-card { border: 1px solid #e8eeea; border-radius: 15px; background: #fcfdfb; }
.details-card { padding: 22px 23px 17px; }
.section-heading { display: flex; align-items: center; justify-content: space-between; }
.section-heading h2 { margin: 0; color: #24463a; font: 700 17px Manrope, sans-serif; letter-spacing: -.5px; }
.section-heading .eyebrow { margin-bottom: 6px; font-size: 9px; }
.detail-spark { color: #7fb393; font-size: 23px; }
.detail-list { display: grid; grid-template-columns: 1fr 1fr; margin-top: 15px; }
.detail-item { position: relative; display: grid; grid-template-columns: 28px 1fr; align-items: center; min-height: 63px; padding: 8px 5px 8px 0; border-top: 1px solid #edf1ed; }
.detail-icon { grid-row: span 2; display: grid; width: 23px; height: 23px; place-items: center; border-radius: 7px; font-size: 14px; }
.humidity { color: #668ec0; background: #edf3fa; }
.wind { color: #72a58a; background: #eaf4ed; }
.rain { color: #719bc3; background: #eef5fa; }
.sun { color: #c09148; background: #fbf3e5; }
.detail-name { color: #839188; font-size: 9px; }
.detail-item strong { position: absolute; top: 9px; right: 6px; color: #2b493a; font: 700 13px Manrope, sans-serif; }
.detail-caption { color: #a1aaa4; font-size: 9px; }

.forecast-card { margin-top: 17px; padding: 21px 24px; }
.forecast-heading { margin-bottom: 15px; }
.section-aside, .week-note { display: flex; align-items: center; gap: 7px; color: #8d9992; font-size: 10px; }
.rain-key { display: inline-block; width: 6px; height: 6px; border-radius: 50%; background: #82a9c8; }
.hourly-list { display: grid; grid-template-columns: repeat(8, minmax(0, 1fr)); }
.hour-item { display: flex; min-width: 0; flex-direction: column; align-items: center; gap: 9px; padding: 13px 4px 5px; border-left: 1px solid #edf1ed; }
.hour-item:first-child { border-left: 0; }
.hour-time { color: #86948b; font-size: 10px; white-space: nowrap; }
.hour-current .hour-time { color: #438061; font-weight: 700; }
.hour-icon { font-size: 18px; }
.hour-temp { color: #314c3d; font: 700 14px Manrope, sans-serif; }
.hour-rain { display: flex; align-items: center; gap: 4px; color: #8ca6b7; font-size: 9px; }
.loading-line { padding: 24px 0 9px; color: #91a097; font-size: 12px; text-align: center; }
.week-note { gap: 9px; }
.week-note span { color: #83aa8f; font-size: 15px; }
.week-list { margin-top: 2px; }
.week-row { display: grid; grid-template-columns: 72px 58px 34px minmax(110px, 1fr) 55px 35px minmax(70px, 1.1fr) 35px; align-items: center; gap: 9px; min-height: 44px; border-top: 1px solid #edf1ed; }
.week-day { color: #42594a; font-size: 11px; font-weight: 700; }
.week-date { color: #a0aaa4; font-size: 10px; }
.week-icon { font-size: 17px; }
.week-condition { color: #718078; font-size: 10px; }
.week-rain { display: flex; align-items: center; gap: 5px; color: #8da6b6; font-size: 9px; }
.week-low, .week-high { color: #86938b; font: 600 11px Manrope, sans-serif; text-align: right; }
.week-high { color: #334d3e; }
.temp-track { position: relative; height: 4px; overflow: hidden; border-radius: 5px; background: #edf0e9; }
.temp-track span { position: absolute; top: 0; height: 100%; border-radius: 5px; background: linear-gradient(90deg, #b8d7a1, #efc473); }
.page-footer { display: flex; justify-content: space-between; margin-top: 21px; color: #a4ada7; font-size: 8px; font-weight: 600; letter-spacing: 1px; }
.page-footer span:last-child { font-size: 9px; font-weight: 400; letter-spacing: 0; }
.page-footer b { margin-left: 5px; color: #76a783; font-size: 13px; vertical-align: -1px; }

@media (min-width: 1500px) {
  .dashboard { padding-top: 54px; }
  .current-card { min-height: 305px; }
  .current-main { min-height: 205px; }
}
@media (max-width: 1050px) {
  .sidebar { width: 210px; padding-right: 17px; padding-left: 17px; }
  .main-content { margin-left: 210px; }
  .topbar { padding-right: 28px; padding-left: 28px; }
  .dashboard { padding-right: 28px; padding-left: 28px; }
  .overview-grid { grid-template-columns: minmax(0, 1.2fr) minmax(270px, .9fr); }
  .weather-art { right: -15px; transform: scale(.85); transform-origin: center right; }
  .week-row { grid-template-columns: 60px 48px 27px minmax(75px, 1fr) 47px 30px minmax(45px, .8fr) 30px; gap: 6px; }
}
@media (max-width: 780px) {
  .sidebar { position: static; width: 100%; height: auto; overflow: visible; flex-direction: row; align-items: center; padding: 12px 20px; border-right: 0; border-bottom: 1px solid #e8eeea; }
  .brand { margin: 0 auto 0 0; font-size: 21px; }
  .brand-mark { width: 30px; height: 30px; }
  .side-label, .saved-label, .saved-city, .sidebar-note, .sidebar-bottom, .sidebar-credit { display: none; }
  .navigation { display: flex; gap: 4px; }
  .nav-link { gap: 7px; padding: 9px; font-size: 11px; }
  .nav-icon { width: auto; }
  .main-content { margin-left: 0; }
  .topbar { height: 62px; padding: 0 20px; }
  .breadcrumb { display: none; }
  .search-wrap { width: auto; flex: 1; margin-left: 0; }
  .search-form { width: 100%; }
  .dashboard { padding: 30px 20px 22px; }
  .overview-grid { grid-template-columns: 1fr; }
  .current-card { min-height: 270px; }
  .details-card { padding-bottom: 12px; }
  .detail-list { grid-template-columns: repeat(4, 1fr); gap: 8px; }
  .detail-item { grid-template-columns: 25px 1fr; border-top: 0; }
  .detail-item strong { position: static; grid-column: 2; }
  .detail-caption { grid-column: 2; }
  .detail-icon { grid-row: 1 / span 3; }
}
@media (max-width: 540px) {
  body { min-width: 360px; }
  .sidebar { padding: 11px 14px; }
  .brand { gap: 7px; }
  .navigation { gap: 0; }
  .nav-link { padding: 8px 6px; font-size: 10px; }
  .nav-icon { display: none; }
  .topbar { gap: 9px; padding: 0 14px; }
  .search-form { height: 36px; }
  .unit-toggle button { width: 30px; }
  .dashboard { padding: 25px 14px 18px; }
  .greeting-row { align-items: flex-start; }
  .greeting-row h1 { font-size: 25px; }
  .intro { max-width: 225px; font-size: 11px; }
  .location-actions { align-items: flex-end; flex-direction: column; gap: 5px; }
  .location-chip, .favorite-toggle { margin-bottom: 0; }
  .favorite-toggle { padding: 7px 8px; font-size: 9px; }
  .favorites-section { padding: 14px 12px; }
  .favorite-item { min-width: 145px; }
  .location-chip { gap: 5px; padding: 7px 8px; font-size: 10px; }
  .country { display: none; }
  .current-card { min-height: 256px; padding: 20px 18px 0; }
  .weather-art { top: 22px; right: -36px; transform: scale(.72); }
  .current-main { min-height: 166px; }
  .temperature { font-size: 68px; }
  .temperature > span { font-size: 19px; vertical-align: 20px; }
  .details-card, .forecast-card { padding: 18px 15px; }
  .detail-list { grid-template-columns: 1fr 1fr; }
  .detail-item { min-height: 57px; }
  .section-aside { max-width: 96px; line-height: 1.5; text-align: right; }
  .hourly-list { grid-template-columns: repeat(8, 63px); overflow-x: auto; padding-bottom: 5px; }
  .hour-item { gap: 8px; }
  .week-note { display: none; }
  .week-row { grid-template-columns: 49px 25px 1fr 39px 27px; gap: 6px; min-height: 43px; }
  .week-date, .week-condition, .temp-track { display: none; }
  .week-day { font-size: 10px; }
  .week-icon { text-align: center; }
  .week-rain { font-size: 8px; }
  .week-low, .week-high { font-size: 10px; }
  .page-footer { font-size: 7px; }
}
</style>
