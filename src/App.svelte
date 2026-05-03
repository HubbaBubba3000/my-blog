<script>
  import NavButton from "./lib/NavButton.svelte";
</script>

<header>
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
      Я простой программист-самоучка. решаю свои и чужие проблемы с помощью
      кода. люблю скорость и свободу. свой путь начал в 2019 года еще с паскаля.
      сейчас могу разрабатывать ботов, десктоп приложения и консольные утилиты.
    </p>
    <p class="p2">
      Продолжаю развиваться, в будущем планирую изучать нейросети, девопс и
      низкоуровневые штуки. в этом году планирую писать коммерческие сервисы и
      зарабатывать на своем хобби.
    </p>
  </div>

</main>

<style>
  header {
    display: flex;
    justify-content: center;
    align-items: flex-end;
    padding: 0.5rem 2rem 0 2rem; 
    background: var(--panel);
    min-height: 80px;
  }
  nav {
    display: flex;
    justify-content: center; 
    align-items: center;
    gap: 1rem; 
    width: fit-content;
  }
  main {
    background-image: url("./assets/BG.png");
    background-repeat: no-repeat;
    background-size: cover;
  }
  .main {
    display: grid;
    width: 80%;
    height: 40%;
    justify-self: center;
    align-self: center;

    min-height: calc(80vh - 80px);
    padding: 1rem;
  }
  .p1,
  .p2 {
    color: var(--text);
    width: 40%;
    font-size: var(--psize);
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
</style>
