<script lang="ts">
    let { name, link }: { name: string; link: string } = $props();
</script>

<a class="navbutton" href={link}>{name}</a>

<style>
    @import "./../app.css";
    .navbutton {
        color: var(--text);
        font-size: var(--asize);
        font-family: var(--mono);
    }
</style>
