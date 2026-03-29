<script setup>
import { ref } from 'vue';
import axios from 'axios';
const articlesList = ref([]);

axios.get('http://localhost:8080')
.then(result => {
    articlesList.value = result.data;
}).catch(err => {
});

const searchCondition = ref({
    category: '',
    title: ''
});

const search=function(){
    axios.get('http://localhost:8080/search',{
        params: {...searchCondition.value}
    }).then(result => {
        articlesList.value = result.data;
    }).catch(err => {
    });
}
</script>

<template>
    <div>
        <h1>文章</h1>
        <button>编辑文章</button>
        <button>删除文章</button>
      
    </div>
</template>
