<template>
  <div>
    <v-app-bar app color="primary" dark>
      <div class="d-flex align-center">
        <div class="text-name">{{ User }}</div>
        <div>{{ User2 }}</div>
      </div>

      <v-spacer></v-spacer>
    </v-app-bar>
    <router-view />
  </div>
</template>

<script>
export default {
  data() {
    return {
      User: "",
      User2: "",
    };
  },

  created() {
    this.User = localStorage.getItem("User");
    this.User2 = this.$cookies.get("User");
  },
};
</script>

<style scoped>
.text-name {
  font-family: Arial, Helvetica, sans-serif;
  font-size: 20px;
  font-weight: bold;
  text-transform: uppercase;
}
</style>
