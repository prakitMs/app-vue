<template>
  <div>
    <grading class="card-content" />
  </div>
</template>

<script>
import grading from "@/components/Grading.vue";
export default {
  components: { grading },
};
</script>

<style scoped>
.card-content {
  display: flex;
  justify-content: center;
}
</style>
