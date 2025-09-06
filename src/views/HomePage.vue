<script setup>
import Footer from '../components/footer.vue'
</script>
<template>
  <br />

  <br />
  <br /><br />
  <br /><br />

  <div class="all">
    <div id="one">
      <h1>
        Your Trusted <br />
        Partner for <br />
        Electronic Devices <br />
        Mantainance
      </h1>

      <p>
        Keeping your essential electronics running flawlessly with <br />
        professional, reliable, and swift repair services you can count <br />
        on.
      </p>

      <button id="forbook">Book a Service</button> <button id="en">Enquire Now</button>
    </div>

    <div id="two"></div>
  </div>

  <div class="section1">
    <br /><br />

    <h2>Our Core Services</h2>

    <br />

    <div class="cards-container1">
      <div class="card">
        <svg id="ico" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 640">
          <!--!Font Awesome Free v7.0.0 by @fontawesome - https://fontawesome.com License - https://fontawesome.com/license/free Copyright 2025 Fonticons, Inc.-->
          <path
            d="M144 128C144 92.7 172.7 64 208 64L432 64C467.3 64 496 92.7 496 128L496 512C496 547.3 467.3 576 432 576L208 576C172.7 576 144 547.3 144 512L144 128zM208 128L208 432L432 432L432 128L208 128zM320 536C337.7 536 352 521.7 352 504C352 486.3 337.7 472 320 472C302.3 472 288 486.3 288 504C288 521.7 302.3 536 320 536z"
          />
        </svg>

        <h3>Smartphone Repair</h3>

        <p id="des">
          Expert diagnostics and repairs for all 
          smartphone brands. From cracked 
          screens to battery replacements, we 
          ensure your device runs like new.
        </p>
          <router-link to="/services" id="lm">Learn More</router-link>
      </div>

      <div class="card" id="rcard">
        <svg id="ico" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 640">
          <!--!Font Awesome Free v7.0.0 by @fontawesome - https://fontawesome.com License - https://fontawesome.com/license/free Copyright 2025 Fonticons, Inc.-->
          <path
            d="M64 160C64 124.7 92.7 96 128 96L512 96C547.3 96 576 124.7 576 160L576 400L512 400L512 160L128 160L128 400L64 400L64 160zM0 467.2C0 456.6 8.6 448 19.2 448L620.8 448C631.4 448 640 456.6 640 467.2C640 509.6 605.6 544 563.2 544L76.8 544C34.4 544 0 509.6 0 467.2zM288 224C288 215.2 295.2 208 304 208L336 208C344.8 208 352 215.2 352 224L352 264L392 264C400.8 264 408 271.2 408 280L408 312C408 320.8 400.8 328 392 328L352 328L352 368C352 376.8 344.8 384 336 384L304 384C295.2 384 288 376.8 288 368L288 328L248 328C239.2 328 232 320.8 232 312L232 280C232 271.2 239.2 264 248 264L288 264L288 224z"
          />
        </svg>

        <h3>Laptop & PC Servicing</h3>

        <p id="des">
          Comprehensive maintenance, virus 
          removal, hardware upgrades, and 
          performance optimization for laptops 
          and desktop computers.
        </p>
        <router-link to="/services" id="lm">Learn More</router-link>
      </div>

      <div class="card" id="rcard">
        <svg id="ico" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 640">
          <!--!Font Awesome Free v7.0.0 by @fontawesome - https://fontawesome.com License - https://fontawesome.com/license/free Copyright 2025 Fonticons, Inc.-->
          <path
            d="M96 128C96 92.7 124.7 64 160 64L480 64C515.3 64 544 92.7 544 128L544 512C544 547.3 515.3 576 480 576L160 576C124.7 576 96 547.3 96 512L96 128zM352 496C352 478.3 337.7 464 320 464C302.3 464 288 478.3 288 496C288 513.7 302.3 528 320 528C337.7 528 352 513.7 352 496zM480 128L160 128L160 416L480 416L480 128z"
          />
        </svg>

        <h3>Tablet & Gadget Care</h3>

        <p id="des">
          Specialized servicing for tablets, 
          smartwatches, and other electronic 
          gadgets. We handle software issues,
          physical damage, and component 
          failures.
        </p>
        <router-link to="/services" id="lm">Learn More</router-link>
      </div>
    </div>

    <div class="cards-container2">
      <div class="card">
        <svg id="ico" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 640">
          <!--!Font Awesome Free v7.0.0 by @fontawesome - https://fontawesome.com License - https://fontawesome.com/license/free Copyright 2025 Fonticons, Inc.-->
          <path
            d="M128 64C92.7 64 64 92.7 64 128L64 512C64 547.3 92.7 576 128 576L329.2 576C293 533.4 272 478.5 272 420.4L272 389.3C272 354.9 294 324.3 326.7 313.4L438.7 276.1C441.8 275.1 444.9 274.3 448 273.6L448 234.5C448 217.5 441.3 201.2 429.3 189.2L322.7 82.7C310.7 70.7 294.5 64 277.5 64L128 64zM389.5 240L296 240C282.7 240 272 229.3 272 216L272 122.5L389.5 240zM477.3 552.5L464 558.8L464 370.7L560 402.7L560 422.3C560 478.1 527.8 528.8 477.3 552.6zM453.9 323.5L341.9 360.8C328.8 365.2 320 377.4 320 391.2L320 422.3C320 496.7 363 564.4 430.2 596L448.7 604.7C453.5 606.9 458.7 608.1 463.9 608.1C469.1 608.1 474.4 606.9 479.1 604.7L497.6 596C565 564.3 608 496.6 608 422.2L608 391.1C608 377.3 599.2 365.1 586.1 360.7L474.1 323.4C467.5 321.2 460.4 321.2 453.9 323.4z"
          />
        </svg>

        <h3>Data Recovery & Backup</h3>

        <p id="des">
          Secure data recovery and reliable
          backup solutions to protect your 
          valuable information from accidental 
          loss or system failures.
        </p>
        <router-link to="/services" id="lm">Learn More</router-link>
      </div>

      <div class="card" id="rcard">

        <svg id="ico" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 640">
          <!--!Font Awesome Free v7.0.0 by @fontawesome - https://fontawesome.com License - https://fontawesome.com/license/free Copyright 2025 Fonticons, Inc.-->
          <path
            d="M96 280C96 213.7 149.7 160 216 160L224 160C241.7 160 256 174.3 256 192C256 209.7 241.7 224 224 224L216 224C185.1 224 160 249.1 160 280L160 288L224 288C259.3 288 288 316.7 288 352L288 416C288 451.3 259.3 480 224 480L160 480C124.7 480 96 451.3 96 416L96 280zM352 280C352 213.7 405.7 160 472 160L480 160C497.7 160 512 174.3 512 192C512 209.7 497.7 224 480 224L472 224C441.1 224 416 249.1 416 280L416 288L480 288C515.3 288 544 316.7 544 352L544 416C544 451.3 515.3 480 480 480L416 480C380.7 480 352 451.3 352 416L352 280z"
          />
        </svg>

          <h3>Consultation & Upgrades</h3>

        <p id="des">
          Personalized advice on device 
          performance, potential upgrades, and 
          preventive maintenance strategies to 
          extend the lifespan of your 
          electronics.
        </p>
        <router-link to="/services" id="lm">Learn More</router-link>
      </div>

      <div class="card" id="rcard">
        <svg id="ico" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 640">
          <!--!Font Awesome Free v7.0.0 by @fontawesome - https://fontawesome.com License - https://fontawesome.com/license/free Copyright 2025 Fonticons, Inc.-->
          <path
            d="M128 256L296 256L296 64L288 64C199.6 64 128 135.6 128 224L128 256zM128 304L128 416C128 504.4 199.6 576 288 576L352 576C440.4 576 512 504.4 512 416L512 304L128 304zM512 256L512 224C512 135.6 440.4 64 352 64L344 64L344 256L512 256z"
          />
        </svg>

        <h3>Peripheral Repairs</h3>

        <p id="des">
          Expert repairs for all types of 
          peripherals, including printers,
          scanners, and external drives. We
          ensure your devices are fully functional 
          and optimized for performance.
        </p>
        <router-link to="/services" id="lm">Learn More</router-link>
      </div>
    </div>
  </div>
  <div class="section2">
  <h4>Commited To Exellence In Every Pair</h4>
  <p id="dl">At Emantain Tech, we combine technical expertise with a cusomer-first <br>
  approach to deliver unparalleled service. Our mission is to restore your devices to <br>
  optimal cndition efficiently and affordably, giving your peace of mind. </p>
  <br><br><br>
    <router-link to="/about" id="story">Discover Our Story</router-link>
  </div>
  <Footer />
</template>

<style scoped>
.all {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-left: -2%;
}

#one {
  border: 2px solid #f7f7f7;
  height: 700px;
  width: 760px;
}

#two {
  height: 650px;
  width: 500px;
  border-radius: 10px;
  margin-left: 4%;

  background-repeat: no-repeat;
  background-size: cover;
  animation: slider 8s infinite;
  background-image: linear-gradient(rgba(0, 0, 0, 0.1), rgba(0, 0, 0, 0.1)),
    url(assets/people-repairing-computer-chips.jpg);
}

@keyframes slider {
  0%,
  22% {
    background-image: linear-gradient(rgba(0, 0, 0, 0.1), rgba(0, 0, 0, 0.1)),
      url(src/assets/people-repairing-computer-chips.jpg);
  }
  33% {
    background-image: linear-gradient(rgba(0, 0, 0, 0.1), rgba(0, 0, 0, 0.1)),
      url(src/assets/male-technician-examining-mother-board-with-digital-multimeter.jpg);
  }
  66% {
    background-image: linear-gradient(rgba(0, 0, 0, 0.1), rgba(0, 0, 0, 0.1)),
      url(src/assets/close-up-hands-holding-hardware-components.jpg);
  }
  100% {
    background-image: linear-gradient(rgba(0, 0, 0, 0.1), rgba(0, 0, 0, 0.1)),
      url(src/assets/people-repairing-computer-chips.jpg);
  }
}

#firstImg {
  height: 650px;
  width: 500px;
  border-radius: 10px;
}

h1 {
  margin-top: -1.5%;
  padding-left: 10%;
  font-size: 80px;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  color: rgb(44, 37, 37);
}

p {
  padding-left: 10%;
  font-size: 25px;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  color: rgb(144, 134, 134);
}

#forbook {
  margin-left: 10%;
  padding: 12px 20px;
  border: none;
  border-radius: 10px;
  background-color: blue;
  color: white;
  font-size: 18px;
  cursor: pointer;
  font-family: Arial, Helvetica, sans-serif;
  font-weight: bolder;
  box-shadow: 0px 0px 3px black;
}

#en {
  margin-left: 10%;
  padding: 12px 20px;
  border: none;
  border-radius: 10px;
  background-color: white;
  color: black;
  font-size: 18px;
  cursor: pointer;
  border: 2px solid black;
  font-weight: bolder;
  box-shadow: 0px 0px 3px black;
}

.section1 {
  width: 98%;
  height: 1200%;
  margin: 2rem auto;
  padding: 1rem;
  background-color: white;
  border-radius: 8px;
}

h2 {
  text-align: center;
  font-size: 40px;
  color: rgb(44, 37, 37);
}

.card {
  width: 280px;
  height: 400px;
  margin: 1rem auto;
  padding: 1rem;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 2px rgba(0, 0, 0, 0.1);
  padding-left: 5%;
}

.cards-container1 {
  display: flex;
  justify-content: space-around;
  align-items: center;
  margin-top: 2rem;
}

.cards-container2 {
  display: flex;
  justify-content: space-around;
  align-items: center;
  margin-top: 2rem;
}

#rcard {
  margin-left: -12%;
}

#ico {
  width: 50px;
  height: 50px;
  fill: currentColor;
  color: blue;
}

h3 {
  margin-top: 5%;
  font-size: 24px;
  color: rgb(44, 37, 37);
}

#des {
  font-size: 20px;
  color: rgb(144, 134, 134);
  margin-left: -10%;
}

#lm{
    color: blue;
    font-size: 23px;
    text-decoration: none;
    font-weight: bold;
    font-family: sans-serif;
    margin-top: 12%;
}

.section2 {
  width: 98%;
  height: 500%;
  margin: 2rem auto;
  padding: 1rem;
  background: #F8F7F9;
  border-radius: 8px;
}

h4 {
  text-align: center;
  font-size: 45px;
  color: rgb(44, 37, 37);
}

#dl{
    text-align: center;
    margin-left: -6%;  
    font-size: 30px;
}

#story{
    font-size: 23px;
    text-decoration: none;
    font-weight: bold;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    margin-left: 45%;
    color: rgb(56, 51, 51);
}




</style>
