<template>
	<div class="percent-done-input">
		<input
			ref="inputEl"
			v-model="draft"
			class="input"
			type="text"
			inputmode="numeric"
			:disabled="disabled"
			:aria-label="$t('task.attributes.percentDone')"
			@focus="onFocus"
			@blur="commit"
			@keydown.enter.prevent="commitAndBlur"
		>
		<span
			class="percent-suffix"
			aria-hidden="true"
		>%</span>
	</div>
</template>

<script setup lang="ts">
import {ref, watch} from 'vue'

withDefaults(defineProps<{
	disabled?: boolean
}>(), {
	disabled: false,
})

const percentDone = defineModel<number>({required: true})

const inputEl = ref<HTMLInputElement | null>(null)

function formatPercent(value: number | undefined): string {
	return String(Math.round((value ?? 0) * 100))
}

function clampPercent(value: number): number {
	return Math.min(100, Math.max(0, Math.round(value)))
}

const draft = ref(formatPercent(percentDone.value))
let isFocused = false

watch(percentDone, (value) => {
	if (!isFocused) {
		draft.value = formatPercent(value)
	}
})

function onFocus(event: FocusEvent) {
	isFocused = true
	const target = event.target as HTMLInputElement
	target.select()
}

function commitAndBlur() {
	inputEl.value?.blur()
}

function commit() {
	isFocused = false
	const raw = draft.value.trim().replace(/%$/, '')
	const parsed = raw === '' ? 0 : Number(raw)
	const currentPercent = Math.round((percentDone.value ?? 0) * 100)
	const percent = Number.isFinite(parsed) ? clampPercent(parsed) : currentPercent
	draft.value = String(percent)

	if (percent !== currentPercent) {
		percentDone.value = percent / 100
	}
}
</script>

<style lang="scss" scoped>
.percent-done-input {
	position: relative;
	display: inline-flex;
	align-items: center;
	inline-size: 6.5rem;

	.input {
		block-size: 2rem;
		inline-size: 100%;
		padding-block: 0;
		padding-inline: .5rem 1.5rem;
		text-align: end;
		color: var(--text);

		&:disabled {
			background: transparent;
			border-color: transparent;
			color: var(--text);
			cursor: default;
			opacity: 1;
		}
	}

	.percent-suffix {
		position: absolute;
		inset-block-start: 50%;
		inset-inline-end: .5rem;
		transform: translateY(-50%);
		color: var(--grey-500);
		pointer-events: none;
	}
}
</style>
