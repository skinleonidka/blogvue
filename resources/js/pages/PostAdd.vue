<template>
    <div id="main">

        <!-- Post -->
        <article class="post">
            <h1>Add Post</h1>
            <input type="text" v-model="name" placeholder="Post name"><br>
            <p class="red" v-if="errors.name">
                {{ errors.name.join('.') }}
            </p>
            <input type="text" v-model="subtitle" placeholder="Subtitle"><br>
            <p class="red" v-if="errors.subtitle">
                {{ errors.subtitle.join('.') }}
            </p>
            <input type="text" v-model="anons" placeholder="Anons"><br>
            <p class="red" v-if="errors.anons">
                {{ errors.anons.join('.') }}
            </p>
            <textarea v-model="content" placeholder="Post content"></textarea><br>
            <p class="red" v-if="errors.content">
                {{ errors.content.join('.') }}
            </p>
            <input type="file" id="photo"><br><br>
            <p class="red" v-if="errors.photo">
                {{ errors.photo.join('.') }}
            </p>
            <button type="submit" @click.prevent="postadd" class="button big fit">Добавить пост</button>

        </article>

    </div>
</template>
<script>


export default {
    name: "PostAdd",
    props: ['server', 'changepage'],
    data() {
        return {
            name: null,
            subtitle: null,
            anons: null,
            content: null,
            errors: {},
        };
    },
    methods: {
        postadd() {
            let formdata = new FormData();
            if (this.name) formdata.append('name', this.name);
            if (this.subtitle) formdata.append('subtitle', this.subtitle);
            if (this.anons) formdata.append('anons', this.anons);
            if (this.content) formdata.append('content', this.content);
            let photo = document.querySelector('#photo');
            if (photo.files[0]) {
                formdata.append('photo', photo.files[0]);
            }
            this.server('postadd', 'POST', formdata)
                .then((result) => {
                    if (result.errors) {
                        this.errors = result.errors;
                    }
                    console.log(result);
                    if(result.id){
                    this.changepage("SinglePage", result.id);
                    }
                })
                .catch((error) => console.log('error', error));
        },
    },
}
</script>
