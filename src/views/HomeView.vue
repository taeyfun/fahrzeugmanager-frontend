<script setup lang="ts">
import { ref, computed } from 'vue'
import Fahrzeugliste from '@/components/Fahrzeugliste.vue'
import { fahrzeugAnzahl } from '@/composables/fahrzeugAnzahl'

interface FahrzeugKennzahlen {
  einkaufspreis: number
  verkaufspreis: number
  reserviert: boolean
}

const fahrzeuge = ref<FahrzeugKennzahlen[]>([])

function onGeladen(liste: FahrzeugKennzahlen[]) {
  fahrzeuge.value = liste
  fahrzeugAnzahl.value = liste.length
}

const zahl = new Intl.NumberFormat('de-DE', { maximumFractionDigits: 0 })

const anzahl = computed(() => fahrzeuge.value.length)
const bestandswert = computed(() =>
  fahrzeuge.value.reduce((summe, f) => summe + f.einkaufspreis, 0),
)
const verkaufswert = computed(() =>
  fahrzeuge.value.reduce((summe, f) => summe + f.verkaufspreis, 0),
)
const reserviert = computed(() => fahrzeuge.value.filter((f) => f.reserviert).length)
const tabellenFuss = computed(() =>
  anzahl.value === 0 ? 'Keine Fahrzeuge' : `1–${anzahl.value} von ${anzahl.value} Fahrzeugen`,
)

const heute = new Date()
  .toLocaleDateString('de-DE', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' })
  .toUpperCase()
</script>

<template>
  <main class="page-content">
    <div class="page-heading">
      <div>
        <div class="eyebrow">{{ heute }}</div>
        <h1>Fahrzeugbestand</h1>
        <p>Behalte deinen Bestand und alle wichtigen Kennzahlen im Blick.</p>
      </div>
    </div>

    <section class="stats-grid" aria-label="Bestandskennzahlen">
      <article class="stat-card">
        <div class="stat-top">
          <span>Fahrzeuge im Bestand</span><span class="stat-icon blue">▣</span>
        </div>
        <strong>{{ anzahl }}</strong>
        <div class="stat-foot"><span class="trend">↗</span> Alle Fahrzeuge im Überblick</div>
      </article>
      <article class="stat-card">
        <div class="stat-top"><span>Bestandswert</span><span class="stat-icon violet">€</span></div>
        <strong>{{ zahl.format(bestandswert) }} <small>€</small></strong>
        <div class="stat-foot"><span class="muted-dot"></span> Gesamter Einkaufspreis</div>
      </article>
      <article class="stat-card">
        <div class="stat-top"><span>Verkaufswert</span><span class="stat-icon green">↗</span></div>
        <strong>{{ zahl.format(verkaufswert) }} <small>€</small></strong>
        <div class="stat-foot"><span class="trend">↗</span> Potenzieller Erlös</div>
      </article>
      <article class="stat-card">
        <div class="stat-top"><span>Reserviert</span><span class="stat-icon amber">◷</span></div>
        <strong>{{ reserviert }}</strong>
        <div class="stat-foot"><span class="amber-text">●</span> In Verhandlung</div>
      </article>
    </section>

    <section class="inventory-panel">
      <div class="panel-heading">
        <div>
          <h2>Deine Fahrzeuge</h2>
          <p>Verwalte und sortiere alle Fahrzeuge in deinem Bestand.</p>
        </div>
        <button class="filter-button">☷ <span>Filter</span></button>
      </div>
      <Fahrzeugliste @geladen="onGeladen" />
      <div class="table-footer">
        <span>{{ tabellenFuss }}</span>
        <div class="pagination">
          <button disabled aria-label="Vorherige Seite">‹</button
          ><button class="current-page">1</button
          ><button disabled aria-label="Nächste Seite">›</button>
        </div>
      </div>
    </section>
    <footer class="page-footer">
      <span>© 2024 Fahrwerk</span><span>Mit Sorgfalt für deinen Fuhrpark gemacht <b>✳</b></span>
    </footer>
  </main>
</template>
