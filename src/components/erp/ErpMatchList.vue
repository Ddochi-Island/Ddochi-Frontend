<script setup>
// ERP 매칭 명단 — 재가된 사람의 만남마다 한 줄(1차·2차·밀림 다음 시도), 만남일이 기간 안인 줄만(2026-11-26). 인도 지역·반 버튼과 칸별 소속 필터로 좁히고 시트용(탭 구분) 복사
import { ref, reactive, computed, watch, onMounted, onUnmounted } from 'vue'
import ErpRangePicker from './ErpRangePicker.vue'
import { useErpLoad, monthOf, natCmp, regionLabel } from './erpUtil'
import { usePopup } from '@/composables/usePopup'

const { showToast } = usePopup()
const range = ref(monthOf())
const { loading, error, data, load } = useErpLoad('/api/erp/match-list')
const region = ref('')
const group = ref('')
const loaded = ref(null)
// 기간은 줄마다 그 만남일로 거름 — 날짜 미정 줄은 같은 사람의 다른 만남이 기간 안이면 같이(2026-11-26 사용자 결정)
// high3: ERP '고3 노방' 탭 — 같은 화면에서 합재양에 고3 노방 체크한 사람만(2026-11-29)
const props = defineProps({ high3: { type: Boolean, default: false } })
async function run() { const r = { ...range.value, basis: 'meet', ...(props.high3 ? { high3: 1 } : {}) }; if (await load(r)) loaded.value = r }
watch(region, () => { group.value = '' })

// 사람 한 명을 만남(meets)마다 한 줄로 펼침 — 차수·만남일·결과만 줄마다 다름
const all = computed(() => (data.value?.rows || []).flatMap((p) => (p.meets || []).map((m, i) => ({
    ...p, meet_stage: m.stage, meet_at: m.at, meet_result: m.result, meet_term: m.term, meet_icon: m.icon,
    guide_leaf: ({ '1': '⭕️O', '0': '❌X' })[m.guide_leaf_joined] ?? '—',
    _i: i, _key: `${p.sarang_id}:${i}`,
}))))
const regions = computed(() => [...new Set(all.value.map((r) => r.guide_region).filter(Boolean))].sort(natCmp))
const inRegion = computed(() => all.value.filter((r) => !region.value || r.guide_region === region.value))
const groups = computed(() => (region.value ? [...new Set(inRegion.value.map((r) => r.guide_group).filter(Boolean))].sort(natCmp) : []))
const chipRows = computed(() => inRegion.value.filter((r) => !group.value || r.guide_group === group.value))
// 표 열 — [응답 키, 제목]. 정렬·필터가 같이 씀
const COLS = [
    ['hap_at', '합당한자 날짜'], ['guide_region', '인도 지역'], ['guide_group', '인도 반'], ['guide_district', '인도 구역'],
    ['teacher_region', '교사 지역'], ['teacher_group', '교사 반'], ['teacher_district', '교사 구역'],
    ['name', '섭'], ['guide_name', '인'], ['teacher_name', '교'], ['route', '유형'], ['tool', '도구'], ['recruitment_type', '온/오프'],
    ['meet_stage', '차수'], ['meet_at', '만남일'], ['meet_icon', '진행'], ['meet_result', '결과'], ['first_plan_at', '최초 만남일 예정'], ['first_at', '최초 만남일 완료'], ['consult_at', '상담연결'], ['guide_leaf', '잎사귀 여부'],
]
// 표 제목 아래 칸별 선택 필터(엑셀 필터처럼) — 모든 열, 화면에 보이는 글자 기준. '' = 전체, NONE = 값 없음(2026-11-20)
const NONE = '__none__'
const FILTER_COLS = COLS.map(([k]) => k)
const colFilter = reactive(Object.fromEntries(FILTER_COLS.map((k) => [k, ''])))
watch([region, group], () => { for (const k of FILTER_COLS) colFilter[k] = '' })
// 결과 칸 필터는 13개 결과 이름으로(2026-11-25) — 괄호 속 날짜를 떼고 2차만남은 단기/장기, 밀림은 사유만.
// 13개 목록 밖(옛 기록: 경계취소·갈부탈락…, 진행 예정)은 그 뒤에
const RESULT_KINDS = ['상담연결', '2차만남(단기)', '2차만남(장기)', '연락두절', '갈급부족', '환경비합', '밀림(섭외자미룸)', '밀림(교사못구함)',
    '경계심', '중복섭외', '정신질환', '인성비합', '병가']
const RESULT_COLS = { meet_result: 'meet_term' }
const resultKind = (res, term) => {
    if (!res) return ''
    if (res.startsWith('2차만남(')) return term ? `2차만남(${term})` : '2차만남'
    const delay = res.match(/^밀림\((.+?) - /)
    if (delay) return `밀림(${delay[1]})`
    return res.startsWith('밀림(') ? '밀림' : res
}
const DATE_COLS = { hap_at: 'hap_date', meet_at: 'meet_at', first_at: 'first_at', first_plan_at: 'first_plan_at', consult_at: 'consult_at' }
const cellText = (k, r) => {
    if (DATE_COLS[k]) return day(r[DATE_COLS[k]]) || NONE
    if (RESULT_COLS[k]) return resultKind(r[k], r[RESULT_COLS[k]]) || NONE
    if (k.endsWith('region')) return r[k] ? regionLabel(r[k]) : NONE
    if (k.endsWith('district')) return dist(r[k]) || NONE
    if (k === 'recruitment_type') return onOff(r[k]) || NONE
    return r[k] || NONE
}
const kindRank = (v) => { const i = RESULT_KINDS.indexOf(v); return i < 0 ? RESULT_KINDS.length : i }
const colOptions = (k) => [...new Set(chipRows.value.map((r) => cellText(k, r)))]
    .sort(RESULT_COLS[k] ? (a, b) => kindRank(a) - kindRank(b) || natCmp(a, b) : natCmp)
const colLabel = (k, v) => (v === NONE ? '(없음)' : v)
// 섭·인·교(이름)는 고르기 대신 검색 — 들어간 글자를 포함하면 남김(2026-11-20)
const NAME_COLS = new Set(['name', 'guide_name', 'teacher_name'])
// 이름 자동완성 — ERP 카드 모양 목록(브라우저 기본 datalist 대신). 입력 글자가 들어간 이름 최대 8개, ↑↓·Enter·Esc
const suggestKey = ref('')
const suggestIdx = ref(-1)
const suggestions = (k) => {
    const q = String(colFilter[k] || '').trim()
    return colOptions(k).filter((v) => v !== NONE && (!q || v.includes(q)) && v !== q).slice(0, 8)
}
function pickSuggest(k, v) { colFilter[k] = v; suggestKey.value = '' }
function onSuggestKey(k, e) {
    const list = suggestions(k)
    if (e.key === 'ArrowDown') { e.preventDefault(); suggestKey.value = k; suggestIdx.value = Math.min(suggestIdx.value + 1, list.length - 1) }
    else if (e.key === 'ArrowUp') { e.preventDefault(); suggestIdx.value = Math.max(suggestIdx.value - 1, 0) }
    else if (e.key === 'Enter' && suggestIdx.value >= 0 && list[suggestIdx.value]) { e.preventDefault(); pickSuggest(k, list[suggestIdx.value]) }
    else if (e.key === 'Escape') suggestKey.value = ''
}
const closeSuggestSoon = () => setTimeout(() => { suggestKey.value = '' }, 150)
const colMatch = (k, r) => {
    const f = colFilter[k]
    if (!f) return true
    if (NAME_COLS.has(k)) return !f.trim() || String(r[k] || '').includes(f.trim())
    return cellText(k, r) === f
}
// 최초만남 날짜 순(없는 사람은 맨 뒤, 같으면 합당한자 날짜 순) — 2026-11-20 사용자 요청(전엔 합당한자 날짜 순)
const byFirstMeet = (a, b) => (!a.first_at - !b.first_at) || String(a.first_at || '').localeCompare(String(b.first_at || '')) || String(a.hap_at || '').localeCompare(String(b.hap_at || '')) || a.sarang_id.localeCompare(b.sarang_id) || a._i - b._i
// 노션 데이터베이스처럼 정렬 규칙을 쌓음 — [열, 오름/내림] 여러 개, 위 규칙부터 적용. 빈 값은 항상 맨 뒤,
// 규칙이 없거나 다 같으면 최초만남 날짜 순(2026-11-20)
const COL_LABEL = Object.fromEntries(COLS)
const sorts = ref([])  // [{ key, dir: 1 | -1 }]
const showSort = ref(false)
function addSort() {
    const used = new Set(sorts.value.map((x) => x.key))
    const next = COLS.find(([k]) => !used.has(k))
    if (next) sorts.value.push({ key: next[0], dir: 1 })
}
const bySorts = (a, b) => {
    for (const { key, dir } of sorts.value) {
        const va = key === 'meet_at' ? (a.meet_at ?? '').slice(0, 10) : (a[key] ?? '')
        const vb = key === 'meet_at' ? (b.meet_at ?? '').slice(0, 10) : (b[key] ?? '')
        const c = (!va - !vb) || dir * natCmp(va, vb)
        if (c) return c
    }
    return byFirstMeet(a, b)
}
const sortSummary = computed(() => sorts.value.map(({ key, dir }) => `${COL_LABEL[key]} ${dir === 1 ? '오름차순' : '내림차순'}`).join(' → '))
const rows = computed(() => chipRows.value.filter((r) => FILTER_COLS.every((k) => colMatch(k, r)))
    .sort(bySorts))
const filtering = computed(() => FILTER_COLS.some((k) => colFilter[k]))
const clearFilters = () => { for (const k of FILTER_COLS) colFilter[k] = '' }
const people = (list) => new Set(list.map((r) => r.sarang_id)).size
const count = (list, key, v) => people(list.filter((r) => r[key] === v))

const md = (ymd) => `${Number(ymd.slice(5, 7))}/${Number(ymd.slice(8, 10))}`
// 시트처럼 M/D. 합당한자 날짜(hap_date)는 서버가 KST 날짜로 줌. 만남 날짜(MATCHED_AT·만남 예정일)는
// 입력한 벽시계 시각이 Z 붙은 채 저장돼 있어서 옮기지 않고 날짜만(옮기면 저녁 만남이 다음 날로 밀림)
const day = (iso) => (iso ? md(iso.slice(0, 10)) : '')
const onOff = (t) => (t === 'ONLINE' ? '온라인' : t === 'OFFLINE' ? '오프라인' : '')
const dist = (d) => (d ? `${d}구역` : '')
const num = (g) => String(g ?? '').replace(/반$/, '')
// 2차만남·밀림 결과의 괄호 속 날짜를 단기/장기 색으로 — 서버가 *_term으로 줌(다음 만남까지 3일 이내 단기, 2026-11-20)
const splitDate = (text) => { const m = String(text || '').match(/^(.*?)(\d{1,2}\/\d{1,2})(\)?)$/); return m ? [m[1], m[2], m[3]] : [text, '', ''] }
const TERM_CLASS = { 단기: 'erp-term-short', 장기: 'erp-term-long' }
// 스프레드시트에 그대로 붙게 탭 구분(TSV) — 칸 안의 탭·줄바꿈은 공백으로
const cell = (v) => String(v ?? '').replace(/[\t\r\n]+/g, ' ').trim()
// 시트 양식 한 줄 — COLS 순서 그대로. 지역·반·구역은 숫자만(2026-12-01)
const vals = (r) => [
    day(r.hap_date), r.guide_region, num(r.guide_group), r.guide_district,
    r.teacher_region, num(r.teacher_group), r.teacher_district,
    r.name, r.guide_name, r.teacher_name, r.route, r.tool, onOff(r.recruitment_type), r.meet_stage,
    r.meet_at?.slice(0, 10), r.meet_icon, r.meet_result, day(r.first_plan_at), day(r.first_at), day(r.consult_at), r.guide_leaf,
].map(cell)
function writeClip(lines, what) {
    navigator.clipboard.writeText(lines.join('\n')).catch(() => {})
    showToast(`📋 ${what} 복사됨 — 시트에 붙여넣으세요`)
}
// 제목 줄 없이 데이터만 — 시트 2행(제목 아래)부터 바로 붙게(2026-12-01)
function copy() { writeClip(rows.value.map((r) => vals(r).join('\t')), `${rows.value.length}줄`) }

// 엑셀처럼 칸 고르기(2026-12-01) — 드래그로 범위, 열 제목·줄 번호 클릭으로 열·줄 전체, Shift로 넓힘,
// Cmd/Ctrl+클릭·드래그로 떨어진 칸·열을 더함, Cmd/Ctrl+C로 시트 양식 복사(고른 줄·칸만 모아서)
const ranges = ref([]) // [{ r0, c0, r1, c1 }] — 시작 칸·끝 칸(줄은 rows 순서, 칸은 COLS 순서). 마지막 것이 지금 넓히는 범위
let dragging = false
watch(rows, () => { ranges.value = [] })
const lastRow = () => rows.value.length - 1
const norm = (s0) => ({ r0: Math.min(s0.r0, s0.r1), r1: Math.max(s0.r0, s0.r1), c0: Math.min(s0.c0, s0.c1), c1: Math.max(s0.c0, s0.c1) })
const same = (a, b) => ['r0', 'r1', 'c0', 'c1'].every((k) => norm(a)[k] === norm(b)[k])
function pick(r0, c0, r1, c1, e) {
    const add = e && (e.metaKey || e.ctrlKey)
    const cur = ranges.value
    if (e?.shiftKey && cur.length) ranges.value = [...cur.slice(0, -1), { ...cur[cur.length - 1], r1, c1 }]
    else if (add && cur.some((x) => same(x, { r0, c0, r1, c1 }))) ranges.value = cur.filter((x) => !same(x, { r0, c0, r1, c1 }))  // 다시 누르면 뺌
    else ranges.value = add ? [...cur, { r0, c0, r1, c1 }] : [{ r0, c0, r1, c1 }]
}
const pickCol = (c, e) => rows.value.length && pick(0, c, lastRow(), c, e)
const pickRow = (r, e) => pick(r, 0, r, COLS.length - 1, e)
const pickAll = () => rows.value.length && pick(0, 0, lastRow(), COLS.length - 1)
const cellAt = (e) => { const td = e.target.closest('td'); const i = td?.parentElement.dataset.i; return i == null ? null : [+i, td.cellIndex - 1] }
function onDown(e) {
    const at = cellAt(e)
    if (!at || e.button !== 0) return
    e.preventDefault()
    pick(at[0], at[1], at[0], at[1], e)
    dragging = true
}
function onOver(e) {
    const at = dragging && cellAt(e)
    const cur = ranges.value
    if (at && cur.length) ranges.value = [...cur.slice(0, -1), { ...cur[cur.length - 1], r1: at[0], c1: at[1] }]
}
// 고른 칸 칠하기 — 줄이 수천 개라 칸마다 class를 다는 대신 범위마다 nth-child 규칙 하나로(줄 번호 칸이 맨 앞이라 +2)
const selCss = computed(() => ranges.value.map(norm).map((b) =>
    `.erp-match-table tbody tr:nth-child(n+${b.r0 + 1}):nth-child(-n+${b.r1 + 1}) td:nth-child(n+${b.c0 + 2}):nth-child(-n+${b.c1 + 2})`,
).join(', ') + (ranges.value.length ? ' { background: var(--e-blue-soft); box-shadow: inset 0 0 0 1px #C8DEFF; }' : ''))
function onKey(e) {
    if (!ranges.value.length || e.target.closest?.('input, select, textarea')) return
    if (e.key === 'Escape') { ranges.value = []; return }
    if (!(e.metaKey || e.ctrlKey) || e.key.toLowerCase() !== 'c') return
    e.preventDefault()
    // 고른 범위들이 걸친 줄·칸만 모아 표로(떨어진 열은 붙여서) — 고른 범위 밖인 칸은 빈칸
    const bs = ranges.value.map(norm)
    const span = (a, b) => [...new Set(bs.flatMap((x) => Array.from({ length: x[b] - x[a] + 1 }, (_, i) => x[a] + i)))].sort((p, q) => p - q)
    const rs = span('r0', 'r1'), cs = span('c0', 'c1')
    const inSel = (r, c) => bs.some((x) => x.r0 <= r && r <= x.r1 && x.c0 <= c && c <= x.c1)
    const lines = rs.map((ri) => { const v = vals(rows.value[ri]); return cs.map((c) => (inSel(ri, c) ? v[c] : '')).join('\t') })
    writeClip(lines, `${rs.length}줄 × ${cs.length}칸`)
}
const stopDrag = () => { dragging = false }
onMounted(() => { window.addEventListener('keydown', onKey); window.addEventListener('mouseup', stopDrag) })
onUnmounted(() => { window.removeEventListener('keydown', onKey); window.removeEventListener('mouseup', stopDrag) })
</script>

<template>
    <section>
        <component :is="'style'">{{ selCss }}</component>
        <div class="erp-bar">
            <ErpRangePicker v-model="range" />
            <button class="erp-btn" :disabled="loading" @click="run">🔍 조회</button>
        </div>

        <p v-if="loading" class="erp-empty">조회 중…</p>
        <p v-else-if="error" class="erp-error">{{ error }}</p>
        <template v-else-if="data && loaded">
            <div class="erp-section">
                <div class="erp-find-chips" role="group" aria-label="인도 지역">
                    <button :class="['erp-chip', { on: !region }]" :aria-pressed="!region" @click="region = ''">전체 {{ people(all) }}</button>
                    <button v-for="rg in regions" :key="rg" :class="['erp-chip', { on: region === rg }]" :aria-pressed="region === rg" @click="region = rg">
                        {{ regionLabel(rg) }} {{ count(all, 'guide_region', rg) }}
                    </button>
                    <button :class="['erp-btn', { 'erp-sort-on': sorts.length }]" style="margin-left: auto" @click="showSort = !showSort">
                        ⇅ 정렬{{ sorts.length ? ` ${sorts.length}` : '' }}
                    </button>
                    <button v-if="filtering" class="erp-btn" @click="clearFilters">필터 해제</button>
                    <button class="erp-btn" :disabled="!rows.length" @click="copy">시트용 복사</button>
                </div>
                <div v-if="showSort" class="erp-sort-panel">
                    <div v-for="(x, i) in sorts" :key="i" class="erp-sort-rule">
                        <select v-model="x.key" class="erp-filter" aria-label="정렬할 열">
                            <option v-for="[k, label] in COLS" :key="k" :value="k">{{ label }}</option>
                        </select>
                        <select v-model="x.dir" class="erp-filter" aria-label="정렬 방향">
                            <option :value="1">오름차순</option>
                            <option :value="-1">내림차순</option>
                        </select>
                        <button class="erp-sort-x" :aria-label="`${COL_LABEL[x.key]} 정렬 빼기`" @click="sorts.splice(i, 1)">✕</button>
                    </div>
                    <p v-if="!sorts.length" class="erp-sub" style="margin: 0 0 6px">정렬 규칙이 없어요 — 지금은 최초만남 날짜 순이에요.</p>
                    <div class="erp-sort-actions">
                        <button class="erp-filter-clear" :disabled="sorts.length >= COLS.length" @click="addSort">＋ 정렬 추가</button>
                        <button v-if="sorts.length" class="erp-filter-clear" style="color: var(--e-down)" @click="sorts = []">정렬 지우기</button>
                    </div>
                </div>
                <div v-if="groups.length" class="erp-find-chips" role="group" aria-label="인도 반">
                    <button :class="['erp-chip', { on: !group }]" :aria-pressed="!group" @click="group = ''">{{ regionLabel(region) }} 전체</button>
                    <button v-for="g in groups" :key="g" :class="['erp-chip', { on: group === g }]" :aria-pressed="group === g" @click="group = g">
                        {{ g }} {{ count(inRegion, 'guide_group', g) }}
                    </button>
                </div>
                <h3 class="erp-h3">
                    만남일 {{ md(loaded.from) }}~{{ md(loaded.to) }} 매칭 명단 <span class="erp-sub">{{ people(rows) }}명 · {{ rows.length }}줄(만남마다 한 줄) · {{ sorts.length ? `정렬 ${sortSummary}` : '최초만남 날짜 순서' }} · 합당한자 날짜는 재가한 날 · 소속은 인도자·교사의 지금 소속 · 2차만남·밀림 날짜 색 <span class="erp-term-short">단기(3일 이내)</span> / <span class="erp-term-long">장기</span></span>
                </h3>
                <p v-if="!chipRows.length" class="erp-empty">이 기간에 만남이 없어요.</p>
                <div v-else class="erp-table-wrap">
                    <table class="erp-table erp-table-left erp-match-table">
                        <thead>
                            <tr>
                                <th class="erp-rownum erp-pick" title="전체 고르기" @click="pickAll">#</th>
                                <th v-for="([k, label], ci) in COLS" :key="k" scope="col" title="눌러서 열 전체 고르기 · Cmd/Ctrl+클릭으로 여러 열"
                                    :class="['erp-pick', { 'erp-sorted': sorts.some((x) => x.key === k) }]" @click="pickCol(ci, $event)">{{ label }}</th>
                            </tr>
                            <tr class="erp-filter-row">
                                <th class="erp-rownum"></th>
                                <th v-for="[k, label] in COLS" :key="k">
                                    <div v-if="NAME_COLS.has(k)" class="erp-suggest-wrap">
                                        <input v-model="colFilter[k]" type="search" placeholder="검색" autocomplete="off"
                                            :class="['erp-filter', { on: colFilter[k] }]" :aria-label="`${label} 이름 검색`"
                                            role="combobox" :aria-expanded="suggestKey === k && suggestions(k).length > 0"
                                            @focus="suggestKey = k; suggestIdx = -1" @input="suggestKey = k; suggestIdx = -1"
                                            @keydown="onSuggestKey(k, $event)" @blur="closeSuggestSoon">
                                        <ul v-if="suggestKey === k && suggestions(k).length" class="erp-suggest" role="listbox">
                                            <li v-for="(v, i) in suggestions(k)" :key="v" role="option" :aria-selected="i === suggestIdx"
                                                :class="{ on: i === suggestIdx }" @mousedown.prevent="pickSuggest(k, v)">{{ v }}</li>
                                        </ul>
                                    </div>
                                    <select v-if="!NAME_COLS.has(k)" v-model="colFilter[k]" :class="['erp-filter', { on: colFilter[k] }]" :aria-label="`${label} 필터`">
                                        <option value="">전체 ▾</option>
                                        <option v-for="v in colOptions(k)" :key="v" :value="v">{{ colLabel(k, v) }}</option>
                                    </select>
                                </th>
                            </tr>
                        </thead>
                        <tbody @mousedown="onDown" @mouseover="onOver">
                            <tr v-if="!rows.length"><td :colspan="COLS.length + 1" class="erp-zero">필터에 맞는 사람이 없어요.</td></tr>
                            <tr v-for="(r, ri) in rows" :key="r._key" :data-i="ri">
                                <th class="erp-rownum erp-pick" scope="row" @mousedown.prevent.stop="pickRow(ri, $event)">{{ ri + 1 }}</th>
                                <td>{{ day(r.hap_date) }}</td>
                                <td>{{ r.guide_region ? regionLabel(r.guide_region) : '—' }}</td>
                                <td>{{ r.guide_group || '—' }}</td>
                                <td>{{ dist(r.guide_district) || '—' }}</td>
                                <td :class="{ 'erp-zero': !r.teacher_region }">{{ r.teacher_region ? regionLabel(r.teacher_region) : '—' }}</td>
                                <td :class="{ 'erp-zero': !r.teacher_group }">{{ r.teacher_group || '—' }}</td>
                                <td :class="{ 'erp-zero': !r.teacher_district }">{{ dist(r.teacher_district) || '—' }}</td>
                                <td><b>{{ r.name }}</b></td>
                                <td>{{ r.guide_name || '—' }}</td>
                                <td :class="{ 'erp-zero': !r.teacher_name }">{{ r.teacher_name || '—' }}</td>
                                <td>{{ r.route || '—' }}</td>
                                <td>{{ r.tool || '—' }}</td>
                                <td>{{ onOff(r.recruitment_type) }}</td>
                                <td :class="{ 'erp-stage-2': r.meet_stage !== '1차' }">{{ r.meet_stage || '—' }}</td>
                                <td><b>{{ day(r.meet_at) || '미정' }}</b></td>
                                <td :class="{ 'erp-zero': !r.meet_icon }">{{ r.meet_icon || '—' }}</td>
                                <td>
                                    <template v-if="r.meet_result && r.meet_term">{{ splitDate(r.meet_result)[0] }}<span :class="TERM_CLASS[r.meet_term]" :title="r.meet_term">{{ splitDate(r.meet_result)[1] }}</span>{{ splitDate(r.meet_result)[2] }}</template>
                                    <template v-else>{{ r.meet_result || '—' }}</template>
                                </td>
                                <td>{{ day(r.first_plan_at) || '—' }}</td>
                                <td>{{ day(r.first_at) || '—' }}</td>
                                <td>{{ day(r.consult_at) || '—' }}</td>
                                <td>{{ r.guide_leaf }}</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </template>
        <p v-else class="erp-empty">만남일 기간을 고르고 🔍 조회를 누르세요.</p>
    </section>
</template>

<style scoped>
.erp-match-table td { white-space: nowrap; user-select: none; cursor: cell; }
.erp-pick { cursor: pointer; }
.erp-rownum { color: var(--e-faint); font-weight: 500; font-size: 12px; text-align: center; min-width: 32px; }
.erp-stage-2 { color: var(--e-blue); font-weight: 700; }
.erp-term-short { color: var(--e-up); font-weight: 700; }
.erp-sorted { color: var(--e-blue); }
.erp-suggest-wrap { position: relative; }
.erp-suggest { position: absolute; z-index: 20; top: calc(100% + 4px); left: 0; min-width: 120px; max-height: 260px; overflow-y: auto;
    margin: 0; padding: 4px; list-style: none; background: var(--e-card); border: 1px solid var(--e-line); border-radius: 10px;
    box-shadow: 0 6px 18px rgba(25, 31, 40, .12); text-align: left; }
.erp-suggest li { padding: 7px 10px; border-radius: 6px; font-size: 13px; font-weight: 500; color: var(--e-text); cursor: pointer; white-space: nowrap; }
.erp-suggest li:hover, .erp-suggest li.on { background: var(--e-blue-soft); color: var(--e-blue); }
.erp-sort-on { border-color: #C8DEFF; background: var(--e-blue-soft); color: var(--e-blue); font-weight: 600; }
.erp-sort-panel { margin-top: 10px; padding: 12px; border: 1px solid var(--e-line); border-radius: 10px; background: var(--e-head); max-width: 420px; }
.erp-sort-rule { display: flex; gap: 6px; align-items: center; margin-bottom: 6px; }
.erp-sort-rule .erp-filter { width: auto; min-width: 110px; padding: 5px 6px; font-size: 13px; }
.erp-sort-x { border: none; background: none; color: var(--e-faint); cursor: pointer; font-size: 14px; }
.erp-sort-actions { display: flex; gap: 14px; }
.erp-term-long { color: #E8590C; font-weight: 700; }
.erp-filter-row th { background: #fff; padding: 4px 6px; font-weight: normal; }
.erp-filter { width: 100%; min-width: 72px; border: 1px solid var(--e-line); border-radius: 6px; padding: 3px 4px; font-size: 12px; color: var(--e-sub); background: #fff; }
.erp-filter.on { border-color: #C8DEFF; background: var(--e-blue-soft); color: var(--e-blue); font-weight: 600; }
.erp-filter-clear { border: none; background: none; color: var(--e-blue); font-size: 12px; cursor: pointer; padding: 0; white-space: nowrap; }
</style>
