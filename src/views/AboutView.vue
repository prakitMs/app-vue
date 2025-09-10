<template>
  <div class="page-bg">
    <h1 style="margin-left: 35vw">Profile</h1>
    <cardimg />
  </div>
</template>

<script>
import cardimg from "@/components/Cardimg.vue";
export default {
  components: { cardimg },
};
</script>

<style scoped>
.page-bg {
  background-color: #f2fdff;
  min-height: 100vh;
  padding: 20px;
}
</style>
