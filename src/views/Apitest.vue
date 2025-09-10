<template>
  <div>
    <h1>Api Connected</h1>
    <v-btn color="success" @click="newItem()">NewItem</v-btn>
    <v-row>
      <v-col cols="4" v-for="(item, index) in apidata" :key="index">
        <h1>{{ item.name }} {{ item.email }}</h1>
        <v-btn color="info" @click="editItem(item)">EditItem</v-btn>
      </v-col>
    </v-row>
    <v-dialog v-model="dialogEdit" max-width="500px">
      <v-card>
        <v-card-title primary-title> {{ savemode }} </v-card-title>
        <v-card-text>
          <v-row>
            <v-col cols="6">
              <v-text-field
                name="name"
                label="Name"
                id="name"
                v-model="postdata.name"
              ></v-text-field>
            </v-col>
            <v-col cols="6">
              <v-text-field
                name="age"
                label="Age"
                id="age"
                v-model="postdata.age"
              ></v-text-field>
            </v-col>
            <v-col cols="6">
              <v-text-field
                name="email"
                label="E-mail"
                id="email"
                v-model="postdata.email"
              ></v-text-field>
            </v-col>
            <v-col cols="6">
              <v-text-field
                name="phone"
                label="Telphone number"
                id="phone"
                v-model="postdata.phone"
              ></v-text-field>
            </v-col>
            <v-col cols="6">
              <v-text-field
                name="password"
                label="Password"
                id="password"
                v-model="postdata.password"
              ></v-text-field>
            </v-col>
          </v-row>
        </v-card-text>
        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn color="error" text @click="closeItem()">cancle</v-btn>
          <v-btn color="info" text @click="saveSelect()">save</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </div>
</template>

<script>
export default {
  data() {
    return {
      apidata: [],
      id: "",
      //sent data
      postdata: {
        name: "",
        age: "",
        email: "",
        phone: "",
        password: "",
        userStatus: "",
      },
      //clear data
      postdefault: {
        name: "",
        age: "",
        email: "",
        phone: "",
        password: "",
        userStatus: "",
      },
      dialogEdit: false,
    };
  },
  computed: {
    savemode() {
      return this.id === "" ? "NewItem" : "EditItem";
    },
  },

  created() {
    this.getdata();
  },
  methods: {
    newItem() {
      this.id = "";
      this.postdata = { ...this.postdefault };
      this.dialogEdit = true;
    },
    editItem(item) {
      this.id = item._id;
      this.postdata = { ...item };
      this.dialogEdit = true;
    },
    closeItem() {
      this.id = "";
      this.postdata = { ...this.postdefault };
      this.dialogEdit = false;
    },
    saveSelect() {
      if (this.id != "") {
        alert("put");
      } else this.savrPostData();
    },
    getdata() {
      this.axios.get("http://localhost:3000/api/v1/users").then((respone) => {
        console.log(respone.data);
        this.apidata = respone.data.data;
      });
    },
    async savrPostData() {
      try {
        const { data } = await this.axios.post(
          "http://localhost:3000/api/v1/register",
          this.postdata
        );
        console.log(data);
        alert("save complete");
        this.getdata();
        this.closeItem();
      } catch (error) {
        console.log(error);
        alert("error");
      }
    },
  },
};
</script>

<style></style>
