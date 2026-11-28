<template>
        <!-- Header (sidhuvud): Innehåller huvudrubriken för sidan -->
        <header id="huvud-header">
            <h1>Welcome to Babasburger</h1>
            <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?q=80&w=1000" alt="Restaurangbakgrund">
        </header>

        <!-- Main (huvudinnehåll): Omger allt huvudinnehåll, separerat i sektioner -->
        <main>
            <!-- Section 1: Hamburgar-menyn -->
            <section id="burger-section">
                <h2>Select burger</h2>
                <p>This is where you execute burger selection</p>
                
                <!-- Div fungerar som en container (block-element) för varje burgare. 
                     style="display: inline-block" läggs till för att de ska radas upp 
                     horisontellt bredvid varandra istället för staplade under varandra. -->

            <div class ="wrapper">
              <Burger v-for="burger in burgers"
                      v-bind:burger="burger"
                      v-bind:key="burger.name"
                      v-on:orderedBurger="addToOrder($event)"/>
            </div>
        </section>
            
            <hr> <!-- En avdelande linje -->

            <!-- Section 2: Kundinformation -->
<section id = "order-section">
    <h2>Customer information</h2>
    <p>This is where you provide necessary information</p>
    
    <h3>Delivery information:</h3>


    <!-- Formuläret börjar här -->
    <form>
        
        <p>
            <label for="fullname">Full name</label><br>
            <input type="text" id="fullname" v-model="fullName" placeholder="First- and Last name" required="required">
        </p>
        
        <p>
            <label for="email">E-mail</label><br>
            <input type="email" id="email" v-model="email" placeholder="E-mail address" required="required">
        </p>
        
                <!-- Rullgardinsmeny för betalning -->
        <p>
            <label for="payment">Payment options</label><br>
            <select id="payment" v-model="payment">
                <!-- "Credit card" är förvalt tack vare selected="selected" -->
                <option selected="selected" value="creditcard">Credit card</option>
                <option value="swish">Swish</option>
                <option value="paypal">PayPal</option>
                <option value="invoice">Invoice</option>
            </select>
        </p>

              <!-- Radio knappar -->
      <p>
          <label>Gender:</label><br>

          <input type="radio" id="female" name="gender"
                v-model="gender" value="female" required>
          <label for="female">Female</label><br>

          <input type="radio" id="male" name="gender"
                v-model="gender" value="male" required>
          <label for="male">Male</label><br>

          <input type="radio" id="undisclosed" name="gender"
                v-model="gender" value="undisclosed" required>
          <label for="undisclosed">Undisclosed</label><br>
      </p>  

      <div id="map-container">
  <div id="map" v-on:click="setLocation">
    <div id="target" v-bind:style="{ left: location.x + 'px', top: location.y + 'px' }">
      T
    </div>
  </div>
</div>

         <!-- Skapar knappen -->
    <button type="button" v-on:click="placeOrder">Place my order!</button>

    

    </form>

</section>

        </main>
        
        <hr> <!-- En avdelande linje -->

        <!-- Footer (sidfot): För copyright och liknande -->
        
        <footer>
            <p>&copy; 2026 Babasburger Inc.</p>
        </footer>

</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json' 

const socket = io("localhost:3000");

function MenuItem(name, kCal, lactose, gluten, img) {
    this.name = name;
    this.kCal = kCal;
    this.lactose = lactose;
    this.gluten = gluten;
    this.img = img;
}

const myBurgers = [
    new MenuItem("The Fire Burger", 750, true, true, "https://images.unsplash.com/photo-1568901346375-23c9450c58cd?q=80&w=300"),
    new MenuItem("Fried Turkey Burger", 600, true, false, "https://images.unsplash.com/photo-1520072959219-c595dc870360?q=80&w=300"),
    new MenuItem("A Double w/ Cheese", 1800, true, true, "https://images.unsplash.com/photo-1586816001966-79b736744398?q=80&w=300")
];

// Vi lägger till en logg för att se till att allt ser rätt ut
console.log(myBurgers);


export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers: menu,
      orderedBurgers: {},
      location: { x: 0, y : 0 },
      fullName: '',
      email: '',
      payment: 'creditcard',
      gender: 'undisclosed'
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    addOrder: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
      socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: event.clientX - 10 - offset.x,
                                           y: event.clientY - 10 - offset.y },
                                orderItems: ["Beans", "Curry"]
                              }
                 );
    },

    addToOrder: function (event) {
      this.orderedBurgers[event.name] = event.amount
      console.log(this.orderedBurgers);
    },

        setLocation: function (event) {
      var offset = {
        x: event.currentTarget.getBoundingClientRect().left,
        y: event.currentTarget.getBoundingClientRect().top
      };
      this.location.x = event.clientX - 10 - offset.x;
      this.location.y = event.clientY - 10 - offset.y;
    },



        placeOrder: function () {
      socket.emit("addOrder", { 
        orderId: this.getOrderNumber(),
        details: {
          x: this.location.x,
          y: this.location.y
        },
        orderItems: this.orderedBurgers,
        customerInfo: {
          name: this.fullName,
          email: this.email,
          payment: this.payment,
          gender: this.gender
        }
      });
      console.log("Beställning skickad till servern!");
    }

  }

}
</script>

<style>
  #map-container {
  width: 100%;
  height: 400px;
  overflow: scroll; /* Skapar scrollbars så man kan rulla runt på den stora kartan */
  border: 2px solid black;
}

#map {
  width: 1920px;
  height: 1078px;
  background: url("/img/polacks.jpg");
  position: relative; /* VIKTIGT: Gör kartan till nollpunkt för vårt "T" */
  cursor: crosshair;  /* Ändrar muspekaren till ett sikte på kartan */
}

#target {
  position: absolute;
  background: black;
  color: white;
  border-radius: 10px;
  width: 20px;
  height: 20px;
  text-align: center;
  font-size: 14px;
  line-height: 20px;
}


  section {
    margin: 20px;
    padding: 10px;
    border: 2px dashed black;
}

.wrapper {
    display: grid;
    grid-gap: 20px;
    grid-template-columns: 1fr 1fr 1fr; /* Skapar två kolumner med lika stor bredd */
}

.wrapper div {
    padding: 15px;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    font-size: 14pt;
}

/* 3. Skapar en klass för att göra utvald allergi-info fetstilt */
.allergy {
    font-weight: bold;
}

/* Styling för headern */
#huvud-header {
    margin: 0 20px;
    overflow: hidden;
    position: relative;
    height: 300px; /* Justera höjden efter behov */
}

#huvud-header img {
    Opacity: 0.6;
    width: 100%;
    height: auto;
}

#huvud-header h1 {
    position: absolute; 
    top: 110px; 
    left: 0px;
    width: 100%; 
    text-align: center;
    z-index: 1;
    font-family: Georgia, serif;
    font-size: 48px;
}

/* ----------------------------------------------------
   (Färg och Muspekare)
   ---------------------------------------------------- */

/* Ger knapparna (ex. "Place my order!") en liten marginal för säkerhets skull */
button {
    margin-top: 20px;
}

/* Ändrar muspekaren när man håller den över en knapp */
button:hover {
    cursor: pointer; /* Detta ändrar pilen till en klickande hand */
    background-color: lightgrey; /* Knappen byter färg så man ser att den går att klicka på */
}

/* Sätter mörk bakgrund och vit text på burger-sektionen  */
#burger-section {
    background-color: #FFCC99 ;
    color: black;
}

/* Låter beställningssektionen ha kvar vit bakgrund, men vi styr textfärgen tydligt */
#order-section {
    background-color: white;
    color: black;
}



</style>