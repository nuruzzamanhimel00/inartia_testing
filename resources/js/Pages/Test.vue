<template>
    <div>
        <Layout>

            <h1>Test world !!!</h1>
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
