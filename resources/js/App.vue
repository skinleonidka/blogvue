<template>
    <div id="wrapper">
        <HeaderComponent :user="user" :isUser="isUser" :PUBLIC="PUBLIC" />
        <MenuComponent :changepage="changepage" :server="server" :isUser="isUser" :successUser="successUser" />
        <HomePage v-if="page == 'HomePage'" />
        <PostAdd :server="server" :changepage="changepage" v-if="page == 'PostAdd'" />
        <SinglePage :server="server" :PUBLIC="PUBLIC" :pageId="pageId" v-if="page == 'SinglePage'" />
    </div>
    <FooterComponent />
</template>

<script>
import FooterComponent from './components/FooterComponent.vue';
import HeaderComponent from './components/HeaderComponent.vue';
import MenuComponent from './components/MenuComponent.vue';
import HomePage from './pages/HomePage.vue';
import PostAdd from './pages/PostAdd.vue';
import SinglePage from './pages/SinglePage.vue';

export default {
    name: 'App',
    data() {
        return {
            page: 'HomePage',
            pageId: null,
            API: 'http://127.0.0.1:8000/api/',
            PUBLIC: 'http://127.0.0.1:8000/storage/',
            isUser: false,
            user: {},
        };
    },
    components: {
        HeaderComponent,
        MenuComponent,
        FooterComponent,
        HomePage,
        PostAdd,
        SinglePage,
    },
    mounted() {
        if (localStorage.getItem('token')) {
            this.getUser();
        }
    },
    methods: {
        changepage(page, pageId = null) {
            this.page = page;
            this.pageId = pageId;
        },
        getUser() {
            this.server('user')
                .then((result) => {
                    this.user = result;
                    this.isUser = true;
                })
                .catch((error) => console.log('error', error));
        },
        successUser(token) {
            localStorage.setItem('token', token);
            this.isUser = true;
            this.getUser();
        },
        logout() {
            localStorage.removeItem("token");
            this.user = {};
            this.isUser = false;
        },
        async server(route, method = 'GET', formdata = null) {
            const myHeaders = new Headers();
            myHeaders.append('Accept', 'application/json');
            if (localStorage.getItem('token')) {
                myHeaders.append('Authorization', 'Bearer ' + localStorage.getItem('token'));
            }

            const requestOptions = {
                method: method,
                headers: myHeaders,
                redirect: 'follow',
            };
            if (method != 'GET') {
                requestOptions.body = formdata;
            }

            return await fetch(this.API + route, requestOptions).then((response) => {
                if (response.status == 401) {
                    this.logout();
                }
                return response.json();
            });
        },
    },
};
</script>
