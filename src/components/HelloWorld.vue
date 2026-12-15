
<template>
  <div class="hello">
    <h1>{{ msg }}</h1>
    <p>
      Este foi o meu primeiro contacto com Vue.js!
    </p>
    <p>
      Um pequeno projeto para aprender a trabalhar
      com componentes, templates e estilos.
    </p>
  </div>
</template> 

<script>
export default {
  name: "HelloWorld",
  props: {
    msg: String
  }
}
</script>

<style scoped>
.hello {
  text-align: center;
  padding: 30px;
}

h1 {
  color: #42b983;
}

p {
  color: #555;
  line-height: 1.6;
}
</style>
