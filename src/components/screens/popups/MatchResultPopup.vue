<script setup>
import { ref } from 'vue'

const emit = defineEmits(['close', 'pick'])
const met = ref(null)

const common = [
    { label: '경계심', cls: 'res-btn-cancel' },
    { label: '중복섭외', cls: 'res-btn-cancel' },
    { label: '정신질환', cls: 'res-btn-bi' },
    { label: '인성비합', cls: 'res-btn-bi' },
]

const metOptions = [
    { label: '상담연결', cls: 'res-btn-consult' },
    { label: '2차만남(단기)', cls: 'res-btn-2nd' },
    { label: '2차만남(장기)', cls: 'res-btn-2nd' },
    { label: '갈급부족', cls: 'res-btn-bi' },
    { label: '환경비합', cls: 'res-btn-bi' },
    ...common,
]

const notMetOptions = [
    { label: '연락두절', cls: 'res-btn-cancel' },
    { label: '밀림(섭외자미룸)', cls: 'res-btn-delay' },
    { label: '밀림(교사못구함)', cls: 'res-btn-delay' },
    { label: '병가', cls: 'res-btn-cancel' },
    { label: '환경비합', cls: 'res-btn-cancel' },
    ...common,
]
</script>

<template>
    <Teleport to="body">
        <div class="modal-overlay" @click.self="emit('close')">
            <div class="modal-card">
                <span class="modal-close" @click="emit('close')">&times;</span>

                <template v-if="met === null">
                    <div class="modal-title">만남이 진행됐어?</div>
                    <div class="reason-grid">
                        <button type="button" class="reason-btn res-btn-consult"
                                @click="met = true">⭕️ 만났어</button>
                        <button type="button" class="reason-btn res-btn-cancel"
                                @click="met = false">❌ 안 만났어</button>
                    </div>
                </template>

                <template v-else>
                    <div class="modal-title">
                        {{ met ? '⭕️ 만남 진행' : '❌ 만남 미진행' }} · 사유/결과 선택
                    </div>
                    <div class="reason-grid">
                        <button
                            v-for="o in (met ? metOptions : notMetOptions)"
                            :key="o.label"
                            type="button"
                            class="reason-btn"
                            :class="o.cls"
                            @click="emit('pick', o.label, met)"
                        >{{ o.label }}</button>
                    </div>
                    <button type="button" class="reason-btn" @click="met = null">
                        ← 만남 여부 다시 선택
                    </button>
                </template>
            </div>
        </div>
    </Teleport>
</template>
