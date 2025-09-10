<template>
  <v-container class="pa-4" fluid>
    <v-row justify="center">
      <v-col cols="12" md="6" lg="4">
        <v-card>
          <v-img
            src="../assets/images/earth.jpg"
            height="200px"
            width="150px"
            class="ml-4 rounded-lg"
          ></v-img>

          <v-card-title class="headline grey--text text--darken-3">
            นาย ประกฤษฎิ์ สระแก้ว (เอิร์ท)
          </v-card-title>

          <v-card-subtitle>
            จบจาก: มหาวิทยาลัยเคโนโลยีสุระนารี<br />
            สาขา: วิศวกรรมคอมพิวเตอร์
          </v-card-subtitle>

          <v-divider class="my-2"></v-divider>

          <v-card-text>
            <strong>งานอดิเรก:</strong> ดูหนังฝซีรี่ย์, เล่นเกม<br />
            <strong>สิ่งที่ชอบ:</strong> อาหาร,เกมส์<br />
            <strong>สิ่งที่ไม่ชอบ:</strong> รถติด
          </v-card-text>

          <v-card-text>
            <strong>จุดแข็ง:</strong> การแก้ปัญหา, ทำงานเป็นทีม, เรียนรู้ไว<br />
            <strong>ทีมกีฬาที่ชอบ:</strong> ลิเวอร์พูล
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
export default {
  name: "ProfileCard",
};
</script>

<style scoped>
.v-card {
  border-radius: 15px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}
</style>
