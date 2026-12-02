<script setup>
import { useSlideContext } from '@slidev/client'
const { $slidev } = useSlideContext()

// Debug output
console.log('BottomBar mounted', {
  title: $slidev.configs.title,
  author: $slidev.configs.author,
  date: $slidev.configs.date
})

defineProps({
  courseTitle: { type: String, required: false },
  courseCode: { type: String, default: "2023" },
  courseInstructor: { type: String, required: false},
  courseYear: { type: String, required: false},
  courseVenue: { type: String, required: false},
})
</script>

<template>
  <div v-if="$slidev.configs.title" class="bg-barBottom flex absolute w-full bottom-0 left-0 py-0.5 px-2 text-sm flex-items-center">
    <div class="flex flex-items-center gap-3 h-full pl-2 w-full min-w-0 whitespace-nowrap">
     <span>{{ $slidev.configs.author }}</span>
     <div class="divider"></div>
     <span>{{ $slidev.configs.title }}</span>
     <div class="divider"></div>
     <span>{{ $slidev.configs.year }}</span>
     <div class="divider"></div>
     <span>{{ $slidev.configs.venue }}</span>
     <div class="divider"></div>
     <span class="min-w-0 overflow-hidden text-ellipsis">Lecture {{ $slidev.configs.lecture }}</span>
    </div>
  </div>
</template>

<style scoped>

.divider {
  width: 1px; /* Width of the divider line */
  height: 1em; /* Height can be adjusted as needed */
  background-color: azure; /* Color of the divider */
  margin: 2px 0; /* Spacing around the divider */
  flex: none;
}

.bg-barBottom {
  background:  hwb(200 33% 5%);
  background-size: 180% 180%;
  opacity: 1.0;
  color:rgb(0, 8, 8);
}

@keyframes gradient-animation {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}

</style>
