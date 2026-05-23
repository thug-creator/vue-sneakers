<script setup>
const props = defineProps({
  id: Number,
  title: String,
  imageUrl: String,
  price: Number,
  isFavorite: Boolean,
  isAdded: Boolean,
  onFavoriteClick: Function,
  onAddClick: Function
})

const handleFavorite = () => {
  if (props.onFavoriteClick) {
    props.onFavoriteClick(props.id)
  }
}

const handleAdd = () => {
  if (props.onAddClick) {
    props.onAddClick(props.id)
  }
}
</script>

<template>
  <div class="relative bg-white border border-slate-100 rounded-3xl p-5 cursor-pointer transition hover:-translate-y-2 hover:shadow-xl">
    <img
      :src="!isFavorite ? '/like-1.svg' : '/like-2.svg'"
      alt="Like"
      class="absolute top-5 left-5 w-8 h-8 z-10 cursor-pointer hover:scale-110 transition"
      @click.stop="handleFavorite"
    />
    
    <div class="flex justify-center h-48">
      <img :src="`/sneakers/${imageUrl}`" :alt="title" class="object-contain h-full" />
    </div>
    
    <p class="mt-3 font-medium">{{ title }}</p>
    
    <div class="flex justify-between items-center mt-4">
      <div class="flex flex-col">
        <span class="text-slate-400 text-sm">Цена:</span>
        <b class="text-lg">{{ price.toLocaleString() }} руб.</b>
      </div>
      
      <img
        @click.stop="handleAdd"
        :src="!isAdded ? '/plus.svg' : '/checked.svg'"
        alt="Add to cart"
        class="w-8 h-8 cursor-pointer hover:scale-110 transition"
      />
    </div>
  </div>
</template>