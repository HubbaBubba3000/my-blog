<script>
    import NavButton from "./../lib/NavButton.svelte";
    import Title from "./../lib/Title.svelte";
    import Commit from "./../lib/Commit.svelte";
    import ProjectCard from "./../lib/Project-card.svelte";
</script>

<header>
    <div class="logo">my blog</div>
    <nav>
        <NavButton name="projects" link="#projects" />
        <NavButton name="commits" link="#projects" />
        <NavButton name="roadmap" link="#projects" />
        <NavButton name="form" link="#projects" />
        <NavButton name="about" link="#projects" />
    </nav>
</header>
<main>
    <div class="main">
        <p class="p1">
            Я простой программист - самоучка. решаю свои и чужие проблемы с
            помощью кода. люблю скорость и свободу. свой путь начал в 2019 года
            еще с паскаля. сейчас могу разрабатывать ботов, десктоп приложения и
            консольные утилиты.
        </p>
        <p class="p2">
            Продолжаю развиваться, в будущем планирую изучать нейросети, девопс
            и низкоуровневые штуки. в этом году планирую писать коммерческие
            сервисы и зарабатывать на своем хобби.
        </p>
    </div>
    <div style="margin: 30px;">
        <Title title="Last commit" />
        <Commit
            date="15 june 2025"
            project="FalOS"
            message="looong bugging bug fixed fixes"
        />
        <Title title="Best Projects" />
        <div class="project-container">
            <ProjectCard
                name="FalOS"
                description="toy terminal os with own fs and ap"
            />
            <ProjectCard
                name="FalOS"
                description="toy terminal os with own fs and ap"
            />
            <ProjectCard
                name="FalOS"
                description="toy terminal os with own fs and ap"
            />
        </div>
    </div>
</main>

<style>
    main {
        background-image: url(var(--bg-image));
        background-repeat: no-repeat;
        background-size: cover;
    }
    .main {
        display: grid;
        width: 80%;
        height: 40%;
        justify-self: center;
        align-self: center;
        min-height: calc(80vh - 75px);
        padding: 2rem;
    }
    .p1,
    .p2 {
        color: var(--text);
        width: 45%;
        font-size: var(--psize);
        text-align: justify;
    }
    .p1 {
        justify-self: start;
        align-self: start;
        margin: 0;
    }

    .p2 {
        justify-self: end;
        align-self: end;
        margin: 0;
    }
    .project-container {
        display: flex;
        flex-direction: row;
        margin-left: 10%;
    }
</style>
