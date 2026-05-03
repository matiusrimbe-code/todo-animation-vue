<script setup>
import { ref } from 'vue';
import gsap from 'gsap';

const tasks = ref(['Learn HTML', 'Learn CSS', 'Learn Javascript'])

const newTask = ref('')

function addTask() {
    if (newTask.value) {
        tasks.value.unshift(newTask.value)
        newTask.value = ''
    }
}

function removeTask(task) {
    tasks.value = tasks.value.filter((t) => t !== task)
}

function beforeEnter(el) {
    el.style.opacity = 0;
    el.style.transform = 'translateX(-30px)';
}

function enter(el) {
    gsap.to(el, {
        opacity: 1,
        x: 0,
        duration: 0.5,
        delay: el.dataset.index * 0.3,
    });
}

</script>

<template>
    <div class="container">
        <h1 class="title">Task List</h1>
        <input class="input-text" type="text" autofocus=true v-model="newTask" @keyup.enter="addTask()">
        <TransitionGroup name="list" appear @before-enter="beforeEnter" @enter="enter">
            <div class="card-list" v-for="(task, index) in tasks" :key="task" :data-index="index"
                @click="removeTask(task)">{{ task }}</div>
        </TransitionGroup>
    </div>
</template>

<style scoped>
.title {
    margin-bottom: 20px;
}

.input-text {
    padding: 15px 20px;
    width: 100%;
    border-radius: 5px;
    border: 1px solid gray;
    font-size: 20px;
    margin-bottom: 20px;
}

.card-list {
    margin-top: 10px;
    border-radius: 5px;
    background-color: #c0c0c0;
    padding: 15px;
    cursor: pointer;
    font-size: 18px;
    text-align: center;
    width: 300px;
}

.card-list:hover {
    background-color: #dbd9d9;
}

/* .list-enter-from {
    opacity: 0;
    transform: scale(0.6);
}

.list-enter-to {
    opacity: 1;
    transform: scale(1);
}


.list-enter-active {
    transition: all 1s ease;
} */

.list-move {
    transition: all 1s ease;
}

.list-leave-from {
    opacity: 1;
    transform: scale(1);
}

.list-leave-to {
    opacity: 0;
    transform: scale(0);
}

.list-leave-active {
    transition: all 1s ease;
    position: absolute;
}
</style>