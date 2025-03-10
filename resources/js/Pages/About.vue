<template>
    <div>
        <Layout>

        <hr />
        <h1>About Page !!!</h1>
        {{  $page }}
        </Layout>
    </div>
</template>
<script>

import Header from "../components/Header.vue";
import Layout from "../components/Layout.vue";
export default {
    components: {
        Header,
        Layout
    },
    data(){
        return {

        }
    }
}
</script>
