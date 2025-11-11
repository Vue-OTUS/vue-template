<script setup>
import { ref, nextTick, reactive } from "vue";

const text = ref({ qwe: "init" });
const show = ref(true);
const names = reactive(["John", "Kate", "Mike", "Mike"]);
const color = ref("red");
const headerClass = ref("r");
const fontSize = ref("1rem");

const html = ref(`<h1>alert('Hacked')</h1>`);

function change() {
  text.value = "updated";
  show.value = !show.value;
  color.value = "green";
  headerClass.value = "g";
  fontSize.value = "3rem";
  names.splice(2, 1);
  nextTick().then(() =>
    console.log("h1", document.querySelector("h1").textContent)
  );
}
</script>

<template>
  <div>
    <h1
      @click="change()"
      :class="{ green: headerClass === 'g', red: headerClass === 'r' }"
      :data-id="fontSize"
      class="container"
    >
      Hello {{ text }}
    </h1>
    <ol>
      <li v-for="(item, i) in names">
        <a :href="item">{{ i }} - {{ item }}</a>
      </li>
    </ol>
    <div v-html="html"></div>
  </div>
</template>

<style scoped>
h1 {
  color: v-bind("color");
  font-size: v-bind("fontSize");
}
.red {
  color: red;
}
.green {
  color: green;
}
</style>
