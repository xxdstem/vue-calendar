<template>
  <div class="Calendar">
  </div>
</template>

<script>
export default {
  name: 'Calendar',
  props: {
    date: {
      type: [String, Date],
      required: false
    }
  },
  data() {
    return {

    };
  },
  methods: {

  },
  created() {
    console.log(this.date);
  }
};
</script>

<style scoped>

</style>