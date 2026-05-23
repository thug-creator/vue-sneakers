<script setup>
defineProps({
  id: Number,
  title: String,
  imageUrl: String,
  price: Number
})

const emit = defineEmits(['onClickRemove'])

const onClickRemove = () => {
  emit('onClickRemove')
}
</script>

<template>
  <div class="flex items-center border border-slate-200 p-4 rounded-xl gap-4 mb-3">
    <img class="w-16 h-16 object-contain" :src="`/sneakers/${imageUrl}`" :alt="title" />
    <div class="flex flex-col flex-1">
      <p class="text-sm">{{ title }}</p>
      <div class="flex justify-between mt-2">
        <b class="flex-1">{{ price.toLocaleString() }} руб.</b>
        <img
          @click="onClickRemove"
          class="opacity-40 hover:opacity-100 cursor-pointer transition"
          src="/close.svg"
          alt="Remove"
        />
      </div>
    </div>
  </div>
</template>