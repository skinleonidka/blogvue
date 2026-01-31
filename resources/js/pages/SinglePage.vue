<template>
    <div id="main" v-if="post">

        <!-- Post -->
        <article class="post">
            <header>
                <div class="title">
                    <h2><a href="#">{{ post.name }}</a></h2>
                    <p>{{ post.subtitle }}</p>
                </div>
                <div class="meta">
                    <time class="published" datetime="2015-11-01">1 ноября 2015</time>
                    <a href="#" class="author"><span class="name">{{ post.user.name }}</span><img
                            :src="PUBLIC + post.user.avatar" alt="" /></a>
                </div>
            </header>
            <span class="image featured"><img :src="PUBLIC + post.user.avatar" alt="" /></span>
            <p>Mauris neque quam, fermentum ut nisl vitae, convallis maximus nisl. Sed mattis nunc id lorem euismod
                placerat. Vivamus porttitor magna enim, ac accumsan tortor cursus at. Phasellus sed ultricies mi non
                congue ullam corper. Praesent tincidunt sed tellus ut rutrum. Sed vitae justo condimentum, porta lectus
                vitae, ultricies congue gravida diam non fringilla.</p>
            <p>Nunc quis dui scelerisque, scelerisque urna ut, dapibus orci. Sed vitae condimentum lectus, ut imperdiet
                quam. Maecenas in justo ut nulla aliquam sodales vel at ligula. Sed blandit diam odio, sed fringilla
                lectus molestie sit amet. Praesent eu tortor viverra lorem mattis pulvinar feugiat in turpis. Class
                aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Fusce ullamcorper
                tellus sit amet mattis dignissim. Phasellus ut metus ligula. Curabitur nec leo turpis. Ut gravida purus
                quis erat pretium, sed pellentesque massa elementum. Fusce vestibulum porta augue, at mattis justo.
                Integer sed sapien fringilla, dapibus risus id, faucibus ante. Pellentesque mattis nunc sit amet tortor
                pellentesque, non placerat neque viverra. </p>
            <footer>
                <ul class="stats">
                    <li><a href="#">Edit</a></li>
                    <li><a href="#" class="red">Delete</a></li>
                    <li><a href="#" class="red">Blocked</a></li>
                    <li><a href="#" class="icon fa-heart">28</a></li>
                    <li><a href="#" class="icon fa-comment">128</a></li>
                </ul>
            </footer>
        </article>
        <div class="comments">
            <section class="comments">
                <h3>Comments</h3>
                <div>
                    <textarea v-model="comment"></textarea><br>
                    <p class="red" v-if="errors.comment">
                        {{ errors.comment.join('.') }}
                    </p>
                    <button @click="addComment" type="button" class="button big fit">
                        Add Comment
                    </button>
                </div>
            </section>
            <article class="comment" v-for="value in comments">
                <div class="comment-autor">
                    <a href="#"><img :src="PUBLIC + value.user.avatar"></a>
                    <a href="#">{{ value.user.name }}</a>
                </div>
                <p>{{ value.comment }}</p>
            </article>
        </div>
    </div>

</template>
<script>
export default {
    props: ['server', 'pageId', 'PUBLIC'],
    name: "SinglePage",
    data() {
        return {
            post: null,
            comments: [],
            comment: null,
            errors: {},
        };
    },
    mounted() {
        this.getPost();
    },
    methods: {
        getPost() {
            this.server('post/' + this.pageId)
                .then((result) => {
                    this.post = result.post;
                    this.comments = result.comments;
                })
                .catch((error) => console.log('error', error));
        },
        addComment() {
            let formdata = new FormData();
            this.server('comment/' + this.pageId, 'POST', formdata)
                .then((result) => {
                    if (result.errors) {
                        this.errors = result.errors;
                    } else {
                        this.getPost();
                    }
                })
                .catch((error) => console.log('error', error));
        },
    },
};
</script>