<script setup lang="ts">
interface Props {
  label: string;
  modelValue: string | number;
  type?: string;
  placeholder: string;
  error?: string;
}

const props = defineProps<Props>();

const emit = defineEmits<{
  (e: "update:modelValue", value: string | number): void;
}>();

const handleInput = (event: Event) => {
  const target = event.target as HTMLInputElement;
  const value = target.type === "number" ? Number(target.value) : target.value;
  emit("update:modelValue", value);
};
</script>

<template>
  <div class="flex flex-col w-full">
    <label class="text-sm font-semibold text-gray-700 mb-1">{{ label }}</label>
    <input
      :type="type || 'text'"
      :value="modelValue"
      :placeholder="placeholder"
      :class="[
        'border rounded-lg p-2 outline-none transition-all ',
        error
          ? 'border-red-500 focus:ring-1 focus:ring-black-red-500'
          : 'border-gray-300 focus:border-indigo-500 focus:ring-1 focus:ring-indigo-500',
      ]"
      @input="handleInput"
    />
    <p v-if="error" class="text-red-500 text-xs mt-1">{{ error }}</p>
  </div>
</template>
