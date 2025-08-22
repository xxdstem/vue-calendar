<template>
  <div id="app">
    <Calendar :date="new Date()"/>
  </div>
</template>

<script>
import Calendar from './components/Calendar.vue';

export default {
  name: 'app',
  components:{
    Calendar
  }
}
</script>