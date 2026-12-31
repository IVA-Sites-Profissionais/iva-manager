<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const props = defineProps({
  modelValue: { type: [String, Number], default: '' },
  options: { type: Array, default: () => [] },
  placeholder: { type: String, default: 'Selecione...' },
  ariaLabel: { type: String, default: '' },
})

const emit = defineEmits(['update:modelValue'])

const rootRef = ref(null)
const isOpen = ref(false)
const activeIndex = ref(-1)

const selectedOption = computed(() =>
  props.options.find(opt => opt.value === props.modelValue) ?? null
)

function open() {
  if (isOpen.value) return
  isOpen.value = true
  const idx = props.options.findIndex(opt => opt.value === props.modelValue)
  activeIndex.value = idx >= 0 ? idx : 0
}

function close() {
  isOpen.value = false
  activeIndex.value = -1
}

function toggle() {
  isOpen.value ? close() : open()
}

function select(option) {
  emit('update:modelValue', option.value)
  close()
}

function onKeydown(event) {
  if (!isOpen.value) {
    if (event.key === 'ArrowDown' || event.key === 'ArrowUp' || event.key === 'Enter' || event.key === ' ') {
      event.preventDefault()
      open()
    }
    return
  }

  if (event.key === 'Escape') {
    event.preventDefault()
    event.stopPropagation()
    close()
  } else if (event.key === 'ArrowDown') {
    event.preventDefault()
    activeIndex.value = (activeIndex.value + 1) % props.options.length
  } else if (event.key === 'ArrowUp') {
    event.preventDefault()
    activeIndex.value = (activeIndex.value - 1 + props.options.length) % props.options.length
  } else if (event.key === 'Enter' || event.key === ' ') {
    event.preventDefault()
    const opt = props.options[activeIndex.value]
    if (opt) select(opt)
  } else if (event.key === 'Tab') {
    close()
  }
}

function onOutsidePointerDown(event) {
  if (isOpen.value && rootRef.value && !rootRef.value.contains(event.target)) {
    close()
  }
}

watch(() => props.options.length, (len) => {
  if (activeIndex.value >= len) activeIndex.value = Math.max(0, len - 1)
})

onMounted(() => document.addEventListener('pointerdown', onOutsidePointerDown))
onBeforeUnmount(() => document.removeEventListener('pointerdown', onOutsidePointerDown))
</script>

<template>
  <div ref="rootRef" class="custom-select" :class="{ open: isOpen }">
    <button
      type="button"
      class="custom-select-trigger"
      role="combobox"
      :aria-expanded="isOpen"
      :aria-label="ariaLabel || undefined"
      aria-haspopup="listbox"
      @click="toggle"
      @keydown="onKeydown"
    >
      <span class="custom-select-value" :class="{ placeholder: !selectedOption }">
        <span v-if="selectedOption?.dot" class="custom-select-dot" :style="{ background: selectedOption.dot }"></span>
        <span class="custom-select-label">{{ selectedOption ? selectedOption.label : placeholder }}</span>
      </span>
      <i class="bi bi-chevron-down custom-select-chevron"></i>
    </button>

    <Transition name="select-pop">
      <ul v-if="isOpen" class="custom-select-menu" role="listbox">
        <li
          v-for="(option, index) in options"
          :key="option.value"
          role="option"
          :aria-selected="option.value === modelValue"
          class="custom-select-option"
          :class="{ selected: option.value === modelValue, active: index === activeIndex }"
          @mouseenter="activeIndex = index"
          @mousedown.prevent="select(option)"
        >
          <span class="custom-select-option-main">
            <span v-if="option.dot" class="custom-select-dot" :style="{ background: option.dot }"></span>
            <span>{{ option.label }}</span>
          </span>
          <i v-if="option.value === modelValue" class="bi bi-check2 custom-select-check"></i>
        </li>
      </ul>
    </Transition>
  </div>
</template>
