<template>
  <div class="container pt-5">
    <div class="card">
      <h3>Что мы получим после прохождения курса</h3>
      <p><i>{{ currentText }}</i></p>
      <div class="buttons">
        <button 
          v-for="n in 5" 
          :key="n"
          class="btn primary"
          @click="changeText(n)"
        >
          {{ n }}
        </button>
      </div>
      <div class="buttons">
        <button @click="next" class="btn primary" :disabled="isOver" >Следующий</button>
        <button class="btn warning" v-if="flag" @click="over">Закончить</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      vocabulary: {
        1: 'Получение знаний',
        2: 'Обретение навыков',
        3: 'Практический опыт',
        4: 'Поддержку сообщества',
        5: 'Сертификат об окончании'
      },
      currentIndex: 1,
      flag: false,
      isOver: false
    }
  },
  computed: {
    currentText() {
      return this.vocabulary[this.currentIndex]
    }
  },

  methods:{
    changeText(idx){
      this.currentIndex = idx
    },
    next(){
      if(this.currentIndex!==5){
        this.currentIndex++
      }if (this.currentIndex === 5){
        this.flag = true
        this.isOver = true
      }
    },
    over(){
      this.currentIndex = 1
      this.flag = false
      this.isOver = false
    }
  }
}
</script>