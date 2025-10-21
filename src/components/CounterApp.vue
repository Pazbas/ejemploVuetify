<template>
  <v-container class="mt-5" fluid>
    <v-card class="pa-5" outlined>
      <v-row justify="center">
        <v-col cols="12" class="text-center">
          <h2>Contador: {{ count }}</h2>
        </v-col>

        <v-col cols="12" class="text-center">
         <v-btn color="purple" class="mx-2" @click="increment">+1</v-btn>
        <v-btn color="teal" class="mx-2" @click="decrement">-1</v-btn>
     <v-btn color="pink" class="mx-2" @click="reset">Reiniciar</v-btn>
     </v-col>
      </v-row>
    </v-card>

    <v-card class="pa-4 mt-5" outlined>
      <h4>Historial</h4>
      <v-list two-line>
        <v-list-item v-for="(item, index) in history" :key="index">
          <v-list-item-content>
            <v-list-item-title>{{ item }}</v-list-item-title>
          </v-list-item-content>
        </v-list-item>
      </v-list>
    </v-card>
  </v-container>
</template>

<script>
export default {
  data() {
    return {
      count: 0,
      history: []
    }
  },
  methods: {
    increment() {
      this.count++
      this.history.push(`+1 → ${this.count}`)
    },
    decrement() {
      this.count--
      this.history.push(`-1 → ${this.count}`)
    },
    reset() {
      this.history.push(`Reinicio desde ${this.count}`)
      this.count = 0
    }
  }
}
</script>
