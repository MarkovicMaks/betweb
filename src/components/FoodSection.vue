<script setup>
import { ref } from 'vue'

const menu = [
  {
    day: 'Subota',
    num: 1,
    dish: 'Tuna Salata',
    desc: 'Tuna, kukuruz, jaja, kapari — uz svježi kruh.',
    tags: ['Salata', 'Riba']
  },
  {
    day: 'Nedjelja',
    num: 2,
    dish: 'Rižoto',
    desc: 'Kremasti rižoto s povrćem i parmezanom.',
    tags: ['Riža', 'Povrće']
  },
  {
    day: 'Ponedjeljak',
    num: 3,
    dish: 'Bolonjez s Tjesteninom',
    desc: 'Klasični bolonjez, polako kuhan na niskoj vatri.',
    tags: ['Tjestenina', 'Meso']
  },
  {
    day: 'Utorak',
    num: 4,
    dish: 'Istarski Čušpajz',
    desc: 'Gusti varivo od kobasice, bažula i kukuruza.',
    tags: ['Varivo', 'Meso']
  },
  {
    day: 'Srijeda',
    num: 5,
    dish: 'Roštilj Dan',
    desc: 'Ćevapi i pljeskavice od Girnina, uz ajvar i svježi kruh.',
    tags: ['Meso']
  },
  {
    day: 'Četvrtak',
    num: 6,
    dish: 'Sataraš s Tjesteninom',
    desc: 'Umak od paprike, rajčice i luka na maslinovom ulju.',
    tags: ['Tjestenina', 'Povrće']
  },
  {
    day: 'Petak',
    num: 7,
    dish: 'Riba na Gradelama',
    desc: 'Svježa lokalna riba s gradela, ovisi o ulovu tog dana.',
    tags: ['Riba', 'Ovisi o ulovu']
  }
]

// Donut geometry lives in a 0-100 viewBox, so every unit doubles as a
// percentage of the wheel container — no resize listeners required.
const CX = 50
const CY = 50
const R_OUTER = 46
const R_INNER = 17
const R_LABEL = (R_OUTER + R_INNER) / 2
const R_POP = 40
const NUDGE = 2.5

const toRad = (deg) => (deg * Math.PI) / 180
const N = menu.length
const STEP = 360 / N

const slices = menu.map((m, i) => {
  const startDeg = -90 + i * STEP
  const endDeg = -90 + (i + 1) * STEP
  const midDeg = -90 + (i + 0.5) * STEP
  const startRad = toRad(startDeg)
  const endRad = toRad(endDeg)
  const midRad = toRad(midDeg)

  const p = (r, rad) => [CX + r * Math.cos(rad), CY + r * Math.sin(rad)]

  const [x1o, y1o] = p(R_OUTER, startRad)
  const [x2o, y2o] = p(R_OUTER, endRad)
  const [x1i, y1i] = p(R_INNER, startRad)
  const [x2i, y2i] = p(R_INNER, endRad)
  const [lx, ly] = p(R_LABEL, midRad)

  const cos = Math.cos(midRad)
  const sin = Math.sin(midRad)

  return {
    path: `M ${x1i.toFixed(2)} ${y1i.toFixed(2)} L ${x1o.toFixed(2)} ${y1o.toFixed(2)} A ${R_OUTER} ${R_OUTER} 0 0 1 ${x2o.toFixed(2)} ${y2o.toFixed(2)} L ${x2i.toFixed(2)} ${y2i.toFixed(2)} A ${R_INNER} ${R_INNER} 0 0 0 ${x1i.toFixed(2)} ${y1i.toFixed(2)} Z`,
    labelX: lx,
    labelY: ly,
    shortDay: m.day.slice(0, 3).toUpperCase(),
    nudge: `translate(${(cos * NUDGE).toFixed(2)} ${(sin * NUDGE).toFixed(2)})`,
    leftPct: CX + R_POP * cos,
    topPct: CY + R_POP * sin
  }
})

const activeIndex = ref(null)

function setActive(i) {
  activeIndex.value = i
}

function clearActive() {
  activeIndex.value = null
}

function toggleActive(i) {
  activeIndex.value = activeIndex.value === i ? null : i
}
</script>

<template>
  <section id="prehrana" class="section section-alt">
    <span class="eyebrow">Ručkovi</span>
    <h2 class="section-title">Prehrana</h2>
    <p class="section-lead">
      Okvirni jelovnik za ručkove — kuhari će se dogovoriti oko točnog rasporeda i
      prilagoditi ga po potrebi (i po tome što je ostalo u frižideru). Za prve dane
      ponesite <strong>20 € u kešu</strong> po osobi za osnovne namirnice, ostalo se
      nadoplaćuje po potrebi.
    </p>
    <p class="wheel-hint">Pređi mišem (ili dodirni) segment kruga za ručak tog dana.</p>

    <div class="wheel-outer">
      <div class="wheel-wrap">
        <svg viewBox="0 0 100 100" class="wheel-svg">
          <path
            v-for="(s, i) in slices"
            :key="'slice' + i"
            :d="s.path"
            :transform="activeIndex === i ? s.nudge : null"
            class="slice"
            :class="['slice-' + i, { active: activeIndex === i }]"
            tabindex="0"
            @mouseenter="setActive(i)"
            @mouseleave="clearActive()"
            @focus="setActive(i)"
            @blur="clearActive()"
            @click="toggleActive(i)"
          />
          <text
            v-for="(s, i) in slices"
            :key="'label' + i"
            :x="s.labelX"
            :y="s.labelY"
            class="slice-label"
            text-anchor="middle"
            dominant-baseline="middle"
          >{{ s.shortDay }}</text>
        </svg>

        <div class="hub">
          <span class="hub-num">{{ activeIndex !== null ? menu[activeIndex].num : 7 }}</span>
          <span class="hub-text">{{ activeIndex !== null ? menu[activeIndex].day : 'dana, 7 ručkova' }}</span>
        </div>

        <div
          v-for="(m, i) in menu"
          :key="'card' + i"
          class="pop-card"
          :class="{ active: activeIndex === i }"
          :style="{ left: slices[i].leftPct + '%', top: slices[i].topPct + '%' }"
        >
          <span class="pop-day">{{ m.day }} · Dan {{ m.num }}</span>
          <h4>{{ m.dish }}</h4>
          <p>{{ m.desc }}</p>
          <div class="pop-tags">
            <span class="tag" v-for="t in m.tags" :key="t">{{ t }}</span>
          </div>
        </div>
      </div>
    </div>

    <div class="mobile-detail">
      <template v-if="activeIndex !== null">
        <span class="pop-day">{{ menu[activeIndex].day }} · Dan {{ menu[activeIndex].num }}</span>
        <h4>{{ menu[activeIndex].dish }}</h4>
        <p>{{ menu[activeIndex].desc }}</p>
        <div class="pop-tags">
          <span class="tag" v-for="t in menu[activeIndex].tags" :key="t">{{ t }}</span>
        </div>
      </template>
      <p v-else class="mobile-hint">Dodirni dan na krugu da vidiš što se kuha.</p>
    </div>
  </section>
</template>

<style scoped>
.wheel-hint {
  font-size: 0.85rem;
  color: var(--ink-soft);
  margin: -1.5rem 0 2.5rem;
}

.wheel-outer {
  display: flex;
  justify-content: center;
  padding: 150px 0;
}

.wheel-wrap {
  position: relative;
  width: min(60vw, 380px);
  aspect-ratio: 1;
  flex-shrink: 0;
}

.wheel-svg {
  display: block;
  width: 100%;
  height: 100%;
  overflow: visible;
}

.slice {
  fill: var(--blue-deep);
  stroke: var(--sand-light);
  stroke-width: 1;
  cursor: pointer;
  transition: transform 0.25s ease, filter 0.2s ease, stroke-width 0.2s ease;
  outline: none;
}

.slice.active {
  filter: brightness(1.12);
  stroke-width: 1.4;
}

.slice-0 { fill: #0b4f6c; }
.slice-1 { fill: #146a86; }
.slice-2 { fill: #1c7c9c; }
.slice-3 { fill: #4fa9bd; }
.slice-4 { fill: #7fc8d9; }
.slice-5 { fill: #f4c95d; }
.slice-6 { fill: #e76f51; }

.slice-label {
  font-family: var(--font-head);
  font-weight: 600;
  font-size: 4.6px;
  fill: #fff;
  pointer-events: none;
  letter-spacing: 0.02em;
}

.hub {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 34%;
  height: 34%;
  border-radius: 50%;
  background: var(--sand-light);
  box-shadow: inset 0 0 0 1px rgba(11, 79, 108, 0.08);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 0.5rem;
  pointer-events: none;
  z-index: 2;
}

.hub-num {
  font-family: var(--font-head);
  font-weight: 700;
  font-size: 1.6rem;
  color: var(--coral);
  line-height: 1;
}

.hub-text {
  font-size: 0.72rem;
  color: var(--ink-soft);
  margin-top: 0.25rem;
  max-width: 90px;
}

.pop-card {
  position: absolute;
  width: 175px;
  transform: translate(-50%, -50%) scale(0.4);
  background: #fff;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: 1rem 1.1rem;
  opacity: 0;
  pointer-events: none;
  transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.25s ease;
  z-index: 5;
}

.pop-card.active {
  opacity: 1;
  transform: translate(-50%, -50%) scale(1);
}

.pop-day {
  display: block;
  font-family: var(--font-head);
  font-weight: 600;
  font-size: 0.72rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--blue-mid);
  margin-bottom: 0.35rem;
}

.pop-card h4 {
  margin: 0 0 0.35rem;
  color: var(--blue-deep);
  font-family: var(--font-head);
  font-size: 1rem;
}

.pop-card p {
  margin: 0 0 0.6rem;
  font-size: 0.85rem;
  color: var(--ink-soft);
}

.pop-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.tag {
  font-size: 0.68rem;
  font-weight: 600;
  color: var(--coral);
  background: rgba(231, 111, 81, 0.12);
  padding: 0.25em 0.65em;
  border-radius: 999px;
}

.mobile-detail {
  display: none;
}

@media (max-width: 780px) {
  .wheel-outer {
    padding: 0;
  }

  .wheel-wrap {
    width: min(84vw, 300px);
  }

  .pop-card {
    display: none;
  }

  .hub-text {
    font-size: 0.65rem;
  }

  .mobile-detail {
    display: block;
    max-width: 420px;
    margin: 1.5rem auto 0;
    background: #fff;
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    padding: 1.25rem 1.4rem;
    min-height: 92px;
  }

  .mobile-hint {
    margin: 0;
    text-align: center;
    color: var(--ink-soft);
    font-size: 0.9rem;
  }
}
</style>
