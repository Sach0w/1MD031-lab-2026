<template>
  <div>
    <h3>{{ burger.name }}</h3>
    <img v-bind:src="burger.img" v-bind:alt="burger.name" style="width: 250px; height:200px; object-fit cover:">
    <ul>
      <li>{{ burger.kCal }} kCal</li>
      <li v-if="burger.lactose">Contains <span class="allergy">lactose</span></li>
      <li v-if="burger.gluten">Contains <span class="allergy">gluten</span></li>
    </ul>

    Antal: {{ amountOrdered }}
    <button type="button" v-on:click="addBurger">+</button>
    <button type="button" v-on:click="removeBurger">-</button>
  </div>
</template>

<script>
export default {
  name: 'burger',
  props: {
    burger: Object
  },  
  data: function () {
  return {
    amountOrdered: 0,
  }
},

 methods: {
    addBurger: function () {
      this.amountOrdered += 1;
      this.$emit('orderedBurger', {
        name: this.burger.name,
        amount: this.amountOrdered
      });
    },
    removeBurger: function () {
      if (this.amountOrdered > 0) {
        this.amountOrdered -= 1;
        this.$emit('orderedBurger', {
          name: this.burger.name,
          amount: this.amountOrdered
        });
      }
    }
 }
  }


</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
.allergy {
    font-weight: bold;
}


</style>