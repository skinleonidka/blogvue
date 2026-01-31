<template>
    <section id="menu">
        <section>
            <ul class="actions vertical" v-if="!isUser">
                <LoginComponent :server="server" :successUser="successUser"/>
                <RegisterComponent :server="server" :successUser="successUser"/>
            </ul>
            <ul v-else>
              <li><a href="#" @click="changepage('PostAdd')">Добавить пост</a></li>
            </ul>
        </section>
    </section>
</template>

<script>
import RegisterComponent from './RegisterComponent.vue';
import LoginComponent from './LoginComponent.vue';

export default {
    name: 'MenuComponent',
    props: ['server', 'isUser', 'successUser', 'changepage'],
    components: {
        RegisterComponent,
        LoginComponent,
    },
};
</script>
