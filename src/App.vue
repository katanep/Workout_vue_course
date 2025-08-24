<script setup>
import Layout from './components/layouts/Layout.vue';
import Welcome from './components/pages/Welcome.vue';
import Dashboard from './components/pages/Dashboard.vue';
import Workout from './components/pages/Workout.vue';

import{ ref, computed, onMounted } from 'vue'
import { workoutProgram } from './components/utils';

const defaultData = {}
for(let workoutIdx in workoutProgram){
    const workoutData = workoutProgram[workoutIdx]
    defaultData[workoutIdx] = {}

    for (let w of workoutData.workout){
        defaultData[workoutIdx][w.name]= ''
    }
}
const selectedDisplay = ref(1)
const data = ref(defaultData)
const selectedWorkout = ref(-1)

const isWorkoutComplete = computed(()=>{
    const currWorkout = data.value?.[selectedWorkout.value]
    if (!currWorkout){
        return false
    }

    const isCompleteCheck = Object.values(currWorkout).every(ex => !!ex)
    console.log('ISCOMPLETE: ', isCompleteCheck)
    return isCompleteCheck
})

const firstIncompleteWorkoutIndex = computed(() => {
    const allWorkouts = data.value
    if (!allWorkouts) {return-1}

    for (const [index, workout] of Object.entries(allWorkouts)){
        const isComplete = Object.values(workout).every(ex => !!ex)
        if(!isComplete){
            return parseInt(index)
        }
    }
    return -1
})

function handleChengeDisplay(idx){
    selectedDisplay.value = idx
}
function handleSelectWorkout(idx) {
    selectedDisplay.value = 3
    selectedWorkout.value = idx
}
function handleSaveWorkout(){
    localStorage.setItem('workouts', JSON.stringify(data.value))

    selectedDisplay.value = 2

    selectedWorkout.value = -1
}

    function resetPlan (){
    selectedDisplay.value = 2
    selectedWorkout = -1
    data.value = defaultData
    localStorage.removeItem('workouts')

}

  onMounted(() => {
    if (!localStorage) {return}
    console.log('Mounted')
    if (localStorage.getItem('workouts')) {
      // only enter the if block if we find some data saved to the key workouts in localstroage database
      const savedData = JSON.parse(localStorage.getItem('workouts'))
      data.value = savedData
      selectedDisplay.value = 2 // if they have data, then we dont want them landing on the welcome screen every time they enter the app
    }
  })

</script>


<template>
    <Layout>
        <Welcome :handleChengeDisplay="handleChengeDisplay" v-if="selectedDisplay == 1"/>

        <Dashboard :firstIncompleteWorkoutIndex="firstIncompleteWorkoutIndex" 
        :handleSelectWorkout="handleSelectWorkout" 
        :handleChengeDisplay="handleChengeDisplay" 
        v-if="selectedDisplay == 2"/>
        
        <Workout :handleSaveWorkout="handleSaveWorkout" 
        :isWorkoutComplete="isWorkoutComplete" 
        :data="data" 
        :selectedWorkout ="selectedWorkout" 
        :resetPlan ="resetPlan"
        v-if="workoutProgram?.[selectedWorkout]"/>
    </Layout>
</template>
<style scoped>

</style>
