<template>
  <div id="app">
    <Calendar initial-date="2025-08-15"/>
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