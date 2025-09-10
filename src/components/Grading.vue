<template>
  <div>
    <v-card width="500px" class="custom-card">
      <v-card-title primary-title class="custom-text">ตัดเกรด</v-card-title>
      <div>
        <v-text-field
          class="custom-fild"
          name="score"
          v-model.number="score"
          label="กรอกคะแนน"
          id="score"
          type="number"
          clearable
          required
          :rules="[(v) => (v >= 0 && v <= 100) || 'กรอก 0-100']"
        ></v-text-field>
        <v-btn color="success" class="mb-4 ml-4 mt-4" @click="CalculateGrade()"
          >คำนวนเกรด</v-btn
        >
      </div>
      <div v-if="grade.grade" class="grade-section">
        <h3 class="grade-text-custom text-center">
          เกรด
          <span :style="{ color: grade.color }">{{ grade.grade }}</span>
        </h3>
      </div>
    </v-card>
  </div>
</template>

<script>
export default {
  data() {
    return {
      score: "",
      grade: { grade: "", color: "" },
    };
  },
  methods: {
    CalculateGrade() {
      if (this.score >= 80) {
        this.grade = { grade: "A", color: "#3BFF5C" };
      } else if (this.score >= 70) {
        this.grade = { grade: "B", color: "#0040FF" };
      } else if (this.score >= 60) {
        this.grade = { grade: "C", color: "#F7FF00" };
      } else if (this.score >= 50) {
        this.grade = { grade: "D", color: "#FF9800" };
      } else if (this.score >= 0) {
        this.grade = { grade: "F", color: "#FF0000" };
      } else {
        this.grade = { grade: "", color: "" };
      }
    },
  },
};
</script>

<style scoped>
.custom-card {
  /* background-color: #74b0ff; */
  border-radius: 16px;
  margin: 10px 10px 10px 10px;
}
.custom-text {
  /* color: #ffffff; */
  font-weight: bold;
  font-size: 24px;
  padding-left: 24px;
}
.custom-fild {
  /* background-color: #ffffff; */
  margin: 10px 10px 10px 10px;
  border-radius: 16px;
  padding-left: 12px;
}
.grade-section {
  display: flex;
  justify-content: center;
  align-items: center;
}
.grade-text-custom {
  display: inline-block;
  padding: 8px 12px;
  font-size: 20px;
  /* color: #ffffff; */
}
</style>
