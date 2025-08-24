<script setup>
import Grid from '../Grid.vue'
import { gymHealthFacts } from '../utils';
const randomNumber = Math.floor(Math.random()* gymHealthFacts.length)
const todaysFact = gymHealthFacts[randomNumber]

defineProps({
    handleChengeDisplay: Function,
    handleSelectWorkout: Function,
    firstIncompleteWorkoutIndex: Number,
    resetPlan: Function

})

</script>

<template>
    <section id="dashboard">
        <div class="card tip-container">
            <h2>Welcome</h2>
            <div>
                <p class="tip"><strong>Daily tip</strong><br/>{{ todaysFact }}</p>
            </div>
            <button @click="()=>handleSelectWorkout(firstIncompleteWorkoutIndex < 0 ? 0 : firstIncompleteWorkoutIndex)">Start Workout &rarr;</button>
        </div>
        <Grid :firstIncompleteWorkoutIndex="firstIncompleteWorkoutIndex"
             :handleSelectWorkout="handleSelectWorkout"
             :resetPlan="resetPlan"/>
    </section>
</template>
<style scoped>
    .tip-container,
    .tip-container div,
    #dashboard{
        display: flex;
    }

    .tip-container,
    #dashboard{
        flex-direction: column;
    }

    #dashboard{
        gap: 2rem;
    }
    
    .tip-container{
        gap: 1rem;
    }

    @media (min-width:640px ){
        .tip-container{
            gap:1rem;
        }
    }
</style>
