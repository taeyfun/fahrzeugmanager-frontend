<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue'

interface Fahrzeug {
  id: number
  marke: string
  modell: string
  baujahr: number
  kilometerstand: number
  einkaufspreis: number
  verkaufspreis: number
  favorit: boolean
  reserviert: boolean
}

const API_URL = import.meta.env.VITE_API_URL ?? 'http://localhost:8080'

const fahrzeuge = ref<Fahrzeug[]>([])
const fehler = ref<string | null>(null)
const emit = defineEmits<{ geladen: [fahrzeuge: Fahrzeug[]] }>()

async function ladeFahrzeuge() {
  try {
    const response = await fetch(`${API_URL}/fahrzeuge`)
    if (!response.ok) {
      throw new Error(`Server antwortete mit Status ${response.status}`)
    }
    fahrzeuge.value = await response.json()
    emit('geladen', fahrzeuge.value)
    fehler.value = null
  } catch (e) {
    fehler.value = 'Fahrzeuge konnten nicht geladen werden.'
    console.error(e)
  }
}

onMounted(ladeFahrzeuge)

const leeresFormular = () => ({
  marke: '',
  modell: '',
  baujahr: new Date().getFullYear(),
  kilometerstand: 0,
  einkaufspreis: 0,
  verkaufspreis: 0,
  favorit: false,
  reserviert: false,
})

const neuesFahrzeug = reactive(leeresFormular())
const formFehler = ref<string | null>(null)
const speichertGerade = ref(false)

async function fahrzeugHinzufuegen() {
  speichertGerade.value = true
  formFehler.value = null
  try {
    const response = await fetch(`${API_URL}/fahrzeuge`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(neuesFahrzeug),
    })
    if (!response.ok) {
      throw new Error(`Server antwortete mit Status ${response.status}`)
    }
    Object.assign(neuesFahrzeug, leeresFormular())
    await ladeFahrzeuge()
  } catch (e) {
    formFehler.value = 'Fahrzeug konnte nicht gespeichert werden.'
    console.error(e)
  } finally {
    speichertGerade.value = false
  }
}

const numberFormat = new Intl.NumberFormat('de-DE')
const currencyFormat = new Intl.NumberFormat('de-DE', {
  style: 'currency',
  currency: 'EUR',
  maximumFractionDigits: 0,
})
</script>

<template>
  <p v-if="fehler" class="list-error">{{ fehler }}</p>

  <form class="vehicle-form" @submit.prevent="fahrzeugHinzufuegen">
    <h2>Neues Fahrzeug</h2>

    <div class="form-grid">
      <label class="field">
        <span>Marke</span>
        <input v-model="neuesFahrzeug.marke" placeholder="z. B. VW" required />
      </label>
      <label class="field">
        <span>Modell</span>
        <input v-model="neuesFahrzeug.modell" placeholder="z. B. Golf" required />
      </label>
      <label class="field">
        <span>Baujahr</span>
        <input v-model.number="neuesFahrzeug.baujahr" type="number" required />
      </label>
      <label class="field">
        <span>Kilometerstand</span>
        <input v-model.number="neuesFahrzeug.kilometerstand" type="number" min="0" required />
      </label>

      <label class="field">
        <span>Einkaufspreis (€)</span>
        <input v-model.number="neuesFahrzeug.einkaufspreis" type="number" min="0" required />
      </label>
      <label class="field">
        <span>Verkaufspreis (€)</span>
        <input v-model.number="neuesFahrzeug.verkaufspreis" type="number" min="0" required />
      </label>

      <div class="field">
        <span>Markierung</span>
        <div class="chips">
          <label class="chip">
            <input v-model="neuesFahrzeug.favorit" type="checkbox" />
            <span>★ Favorit</span>
          </label>
          <label class="chip">
            <input v-model="neuesFahrzeug.reserviert" type="checkbox" />
            <span>Reserviert</span>
          </label>
        </div>
      </div>

      <div class="field submit-field">
        <button type="submit" :disabled="speichertGerade">
          {{ speichertGerade ? 'Speichert…' : '+ Fahrzeug hinzufügen' }}
        </button>
      </div>
    </div>

    <p v-if="formFehler" class="form-error">{{ formFehler }}</p>
  </form>

  <div class="table-scroll">
    <table class="vehicle-table">
      <thead>
        <tr>
          <th>FAHRZEUG</th>
          <th>BAUJAHR</th>
          <th>KILOMETERSTAND</th>
          <th>EINKAUFSPREIS</th>
          <th>VERKAUFSPREIS</th>
          <th>STATUS</th>
          <th><span class="sr-only">Aktionen</span></th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="f in fahrzeuge" :key="f.id">
          <td>
            <div class="vehicle-cell">
              <div class="vehicle-logo" :class="`brand-${f.marke.toLowerCase()}`">
                {{ f.marke.slice(0, 1) }}
              </div>
              <div>
                <strong>{{ f.marke }} {{ f.modell }}</strong
                ><small
                  >FZG-{{ String(f.id).padStart(4, '0') }}
                  <span v-if="f.favorit" class="favorite">★ Favorit</span></small
                >
              </div>
            </div>
          </td>
          <td>{{ f.baujahr }}</td>
          <td>{{ numberFormat.format(f.kilometerstand) }} <span class="unit">km</span></td>
          <td>{{ currencyFormat.format(f.einkaufspreis) }}</td>
          <td class="selling-price">{{ currencyFormat.format(f.verkaufspreis) }}</td>
          <td>
            <span class="status-pill" :class="f.reserviert ? 'reserved' : 'available'"
              ><i></i>{{ f.reserviert ? 'Reserviert' : 'Verfügbar' }}</span
            >
          </td>
          <td>
            <button class="row-menu" :aria-label="`Aktionen für ${f.marke} ${f.modell}`">
              ···
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.list-error,
.form-error {
  color: #dc2626;
}

.vehicle-form {
  margin-bottom: 24px;
  padding: 20px 24px 24px;
  border: 1px solid rgba(128, 128, 128, 0.3);
  border-radius: 12px;
}

.vehicle-form h2 {
  margin: 0 0 16px;
  font-size: 1rem;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  align-items: end;
  gap: 16px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-width: 0;
}

.field > span {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  opacity: 0.75;
}

.field input:not([type='checkbox']) {
  box-sizing: border-box;
  height: 40px;
  padding: 0 12px;
  border: 1px solid rgba(128, 128, 128, 0.4);
  border-radius: 8px;
  background: transparent;
  color: inherit;
  font: inherit;
}

.field input:focus-visible {
  outline: 2px solid var(--green);
  outline-offset: 1px;
}

/* Favorit / Reserviert als Schalter-Chips */
.chips {
  display: flex;
  gap: 8px;
  height: 40px;
}

.chip {
  flex: 1;
  display: block;
  cursor: pointer;
}

.chip input {
  position: absolute;
  opacity: 0;
  pointer-events: none;
}

.chip span {
  display: flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
  height: 100%;
  padding: 0 12px;
  border: 1px solid rgba(128, 128, 128, 0.4);
  border-radius: 8px;
  font-size: 0.85rem;
  font-weight: 500;
  white-space: nowrap;
  opacity: 1;
  transition:
    background 0.15s,
    border-color 0.15s;
}

.chip:hover span {
  border-color: var(--green);
}

.chip input:checked + span {
  border-color: var(--green);
  background: color-mix(in srgb, var(--green) 15%, transparent);
  color: var(--green);
  font-weight: 600;
}

.chip input:focus-visible + span {
  outline: 2px solid var(--green);
  outline-offset: 1px;
}

/* Button auf derselben Höhe wie die Felder */
.submit-field button {
  box-sizing: border-box;
  height: 40px;
  padding: 0 20px;
  border: 0;
  border-radius: 7px;
  background: var(--green);
  box-shadow: 0 3px 7px #16845d25;
  color: #fff;
  font: inherit;
  font-weight: 600;
  transition:
    background 0.2s,
    transform 0.2s;
}

.submit-field button:hover:not(:disabled) {
  transform: translateY(-1px);
  background: #11744f;
}

.submit-field button:disabled {
  opacity: 0.6;
  cursor: wait;
}

.form-error {
  margin: 12px 0 0;
}

@media (max-width: 900px) {
  .form-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 520px) {
  .form-grid {
    grid-template-columns: 1fr;
  }
}
</style>
