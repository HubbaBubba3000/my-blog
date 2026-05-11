<!-- App.svelte -->
<script>
    import Router from "svelte-spa-router";
    import Home from "./routes/Home.svelte";
    import Projects from "./routes/Projects.svelte";

    const routes = {
        "/": Home,
        "/projects": Projects,
    };
</script>

<Router {routes} />
