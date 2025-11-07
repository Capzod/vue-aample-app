<template>
  <div style="padding: 20px; font-family: sans-serif;">

    <h2>Displaying Data</h2>
    <p>Message: <strong>{{ message }}</strong></p>

    <hr />

    <h2>Reactivity (Counter)</h2>
    <p>Count: <strong>{{ count }}</strong></p>
    <button @click="count++">+ Increase</button>
    <button @click="count--" style="margin-left:10px;">- Decrease</button>

    <hr />

    <h2>Computed Properties</h2>
    <p>Count: <strong>{{ count }}</strong></p>
    <p>Double: <strong>{{ doubleCount }}</strong></p>
    <p>Even/Odd: <strong>{{ isEven ? 'Even' : 'Odd' }}</strong></p>

    <hr />

    <h2>Class & Style Bindings</h2>
    <div
      :class="['box', { danger: count < 0, success: count >= 0 }]"
      :style="{ transform: `scale(${1 + Math.min(Math.abs(count), 5)/50})` }"
    >
      Box reacts to count (neg = red, pos = green)
    </div>

    <hr />

    <h2>Conditional & List Rendering</h2>
    <button @click="showList = !showList">
      {{ showList ? 'Hide' : 'Show' }} Items
    </button>
    <ul v-if="showList">
      <li v-for="(item, i) in items" :key="i">{{ i+1 }}) {{ item }}</li>
    </ul>

    <hr />

    <h2>Event Handling</h2>
    <button @click="sayHello">Click Me</button>
    <p>{{ helloMessage }}</p>

    <hr />

    <h2>Form Input Binding (v-model)</h2>
    <input v-model="email" placeholder="Enter email…" />
    <p>Your email is: {{ email }}</p>

    <hr />

    <h2>Watchers</h2>
    <input v-model="searchText" placeholder="Type something…" />
    <p>Search Value: {{ searchText }}</p>
    <p>Watcher Output: {{ watcherMessage }}</p>

  </div>
</template>

<script>
export default {
  data() {
    return {
      message: "Hii There!!!👋",
      count: 0,

      showList: true,
      items: ["Samp1", "Samp2", "Samp3", "Samp4", "Samp5"],

      helloMessage: "",

      email: "",

      searchText: "",
      watcherMessage: ""
    };
  },

  computed: {
    doubleCount() {
      return this.count * 2;
    },
    isEven() {
      return this.count % 2 === 0;
    }
  },

  watch: {
    searchText(newVal, oldVal) {
      this.watcherMessage = `Changed from "${oldVal}" to "${newVal}"`;
    }
  },

  methods: {
    sayHello() {
      this.helloMessage = "Button Clicked ✅";
    }
  }
};
</script>

<style>
h2 { margin: 10px 0; }
.box {
  width: 260px;
  padding: 14px;
  border-radius: 10px;
  border: 1px solid #dfe3ea;
  background: #fff;
  transition: 0.2s ease;
  text-align: center;
}
.box.success { color: #0f5132; background: #d1e7dd; border-color: #badbcc; }
.box.danger  { color: #842029; background: #f8d7da; border-color: #f5c2c7; }
</style>
