<script setup>
import { onMounted, ref } from 'vue'
import { ScrollAreaRoot, ScrollAreaScrollbar, ScrollAreaThumb, ScrollAreaViewport } from 'reka-ui'

const userSelect = ref('')
onMounted(() => {
  setInterval(() => {
    userSelect.value = document.body.style.webkitUserSelect || '(empty)'
  }, 200)
})
</script>

<template>
  <ol>
    <li>Scroll the list so that the scrollbar appears.</li>
    <li>Press the thumb and drag it a little.</li>
    <li>Hold the button without moving for a second: the scrollbar disappears.</li>
    <li>Move the pointer: the list no longer scrolls. Release the button.</li>
    <li>Try to select this text: <code>body.style.webkitUserSelect</code> is <b>{{ userSelect }}</b>.</li>
  </ol>
  <ScrollAreaRoot type="scroll" style="position: relative; width: 300px; height: 200px; overflow: hidden; border: 1px solid #ccc">
    <ScrollAreaViewport style="width: 100%; height: 100%">
      <p v-for="i in 50" :key="i">Line {{ i }}</p>
    </ScrollAreaViewport>
    <ScrollAreaScrollbar orientation="vertical" style="display: flex; width: 12px; background: #eee">
      <ScrollAreaThumb style="flex: 1; background: gray; border-radius: 6px" />
    </ScrollAreaScrollbar>
  </ScrollAreaRoot>
</template>
