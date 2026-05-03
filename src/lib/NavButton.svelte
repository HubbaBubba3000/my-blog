<script lang="ts">
  let { name, link }: {name: string, link: string} = $props();
</script>

<a class="navbutton" href={link}>{name}</a>

<style>
  .navbutton {
    margin: 11px;
    color: var(--text);
    font-size: var(--asize);
  }

</style>