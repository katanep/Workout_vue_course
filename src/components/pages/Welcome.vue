<script setup>

defineProps({
    handleChengeDisplay: Function
})

</script>

<template>
    <section id="welcome">
        <div class="benefits">
            <h2>Complete this program <br/> you want to...</h2>
            <ul>
                <li>nice</li>
                <li>strong</li>
                <li>heathy body</li>
            </ul>
        </div>
        <div class="card challenge">
            <h3>The traning plan🔥 challenge</h3>
            <p>complete it</p>
            <button @click="() => handleChengeDisplay(2)">Start</button>
        </div>
    </section>
</template>
<style scoped>
#welcome,
.challenge,
.benefits{
    display: flex;
    flex-direction: column;
}

#welcome{
    gap: 1.5rem;
}

.benefits{
    gap: 0.5rem;
}

.challenge{
    gap: 0.25;
}
</style>
