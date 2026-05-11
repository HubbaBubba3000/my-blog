<script lang="ts">
    let { title }: { title: string } = $props();
</script>

<div class="title">

    <h1>
        {title}
    </h1>
    <hr />
</div>
    
<style>
    .title {
        margin: 30px;
    }
    h1 {
        margin-left: 10%;
        color: var(--text);
    }

    hr {
        width: 50%;
        border: none;
        border-top: 2px solid var(--text);
        margin-left: 10%;
    }
</style>
