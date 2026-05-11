<script>
    export let date;      // Строка даты (например, "2025-06-16")
  export let project;   // Название проекта
  export let message;
  let formattedDate1 = ''
  let formattedDate2 = 0
    $: {
    const d = new Date(date);
    const month = d.toLocaleString('en-US', { month: 'short' });
    const day = d.getDate();
    const year = d.getFullYear();
    formattedDate1 = `${month} ${day},`;
    formattedDate2 = year;
  }

</script>

<div class="card">
  <div class="date-section">
    <span class="date-top">{formattedDate1}</span>
    <span class="date-bottom">{formattedDate2}</span>
  </div>

  <div class="divider"></div>

  <div class="info-section">
    <span class="project-name">{project}</span>
    <span class="commit-message">{message}</span>
  </div>

  <div class="arrow">❯</div>
</div>

<style>
  .card {
    display: flex;
    align-items: center;
    gap: 16px;
    background-color:  var(--bg);
    padding: 16px 24px;
    border-radius: 12px;
    font-family: 'Courier New', Courier, monospace; 
    color:  var(--text); 
    cursor: pointer;
    transition: background-color 0.2s ease, transform 0.2s ease;
    width: 50%;
    margin-left: 10%;
    border: 1px solid var(--text);
    box-sizing: border-box;
  }

  .card:hover {
    background-color: var(--bg);
    transform: scale(1.01);
  }

  .date-section {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    line-height: 1.2;
    font-weight: bold;
    font-size: 1.2rem;
  }

  .divider {
    width: 2px;
    height: 28px;
    background-color: var(--text);
    opacity: 0.8;
  }

  /* Информация о проекте */
  .info-section {
    display: flex;
    flex-direction: column;
    gap: 4px;
    flex: 1; 
  }

  .project-name {
    font-weight: bold;
    font-size: 1.2rem;
    color:  var(--text);
  }

  .commit-message {
    font-size: 0.95rem;
    color:  var(--text); 
  }

  /* Стрелка */
  .arrow {
    margin-left: auto; 
    font-size: 2rem;
    font-weight: bold;
    color:  var(--text);
    line-height: 1;
  }
</style>