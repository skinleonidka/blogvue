<template>
    <div id="main">
      <PostComponent />
      <ul class="actions pagination">
        <li><a href="" class="disabled button big previous">Previous Page</a></li>
        <li><a href="#" class="button big next">Next Page</a></li>
      </ul>
    </div>
    <SidebarComponent />
</template>

<script>
import PostComponent from '@/components/PostComponent.vue';
import SidebarComponent from '@/components/SidebarComponent.vue';

export default {
  name: "FooterComponent",
  components: {
    PostComponent,
    SidebarComponent,
  }
};
</script>
