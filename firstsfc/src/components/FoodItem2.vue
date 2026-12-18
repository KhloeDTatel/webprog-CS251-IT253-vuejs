<template>
  <div class="peach">
    <h2>{{ name }}</h2>
    <p>{{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: 'Peach',
      message: 'I like Peach 🍑'
    }
  }
};
</script>

<style>
.peach {
    border: dashed black 1px;
    display: inline-block;
    margin: 10px;
    padding: 10px;
    background-color: rgb(187, 94, 12);
}</style>