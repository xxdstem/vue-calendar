<template>
  <div class="calendar" v-if="calendar.length > 0">
    <div class="calendar-header">
        <button class="changemonth-btn" @click="changeMonth(date.getMonth() - 1)"><</button>
        <span>
            {{ date.toLocaleDateString(locale, { month: 'short', year: 'numeric' }) }}
        </span>
        <button class="changemonth-btn" @click="changeMonth(date.getMonth() + 1)">></button>
    </div>
    <div class="week-header">
        <span v-for="day in header">
            {{ day }}
        </span>
    </div>
    <div class="calendar-grid">
        <div v-for="day in calendar"
            @click="selectDate(day)"
            class="week-day" 
            :class="{'selected': isSameDay(day, selectedDate)}"
        >
            {{ day.getDate() }}
        </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Calendar',
  props: {
    initialDate: {
      type: [String, Date],
      required: false
    }
  },
  data() {
    return {
        locale: "ru-RU",
        header: [],
        calendar: [],
        date: new Date(),
        selectedDate: null
    };
  },
  watch:{
    date(){
        this.initialCalendar() 
    }
  },
  methods: {
    selectDate(date){
        console.log(date);
        this.selectedDate = date;
    },
    changeMonth(month){
        let year = this.date.getFullYear();
        this.date = new Date(year, month, 1);
    },
    daysInMonth(){
        let year = this.date.getFullYear();
        let month = this.date.getMonth();
        const lastDay = new Date(year, month + 1, 0);
        return lastDay.getDate()
    },
    generateCalendar(daysInMonth){
        let year = this.date.getFullYear();
        let month = this.date.getMonth();
        let header = [];
        let calendar = [];
        for(let day = 1; day<=daysInMonth; day++){
            const date = new Date(year, month, day);
            if(day <= 7){
                header.push(date.toLocaleDateString(this.locale,
                     { weekday: 'short' }))
            }
            calendar.push(date)
        }
        return [header, calendar];
    },
    isSameDay(d1, d2) {
        return d1.getFullYear() === d2.getFullYear() &&
            d1.getDate() === d2.getDate() &&
            d1.getMonth() === d2.getMonth();
    },
    initialCalendar(){
        const daysInMonth = this.daysInMonth();
        const [header, calendar] = this.generateCalendar(daysInMonth);

        this.header = header;
        this.calendar = calendar;
    },
  },
  created() {
    if(this.initialDate !== undefined){   
        this.date = new Date(this.initialDate);
    }
    this.initialCalendar();
    this.selectedDate = this.date;
  }
};
</script>

<style scoped>
    .calendar{
        width: 360px;
        height: 400px;
    }
    .calendar-header{
        display: flex;
        flex-direction: row;
        justify-content: space-between;
                padding: 8px;
            }
    .calendar-grid, .week-header{
        text-align: center;
        display: grid;
        padding: 0px 4px;
                grid-template-columns: repeat(7, 1fr);;
    }
    .week-header{
                font-size: 80%;
        }
    .calendar-grid{
        padding: 8px 4px;
    }
    .calendar-grid>.week-day.selected{
        background-color: red;
    }
    .week-day{
                cursor: pointer;
    }
</style>