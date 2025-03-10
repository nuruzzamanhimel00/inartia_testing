<template>
    <div>
        <Link :href="href">{{data}}</Link>

    </div>
</template>
<script>
import { Link } from '@inertiajs/vue3'

export default {
    props:['data','href'],
    components: {
        Link
    },
    data(){
        return {

        }
    }
}
</script>
