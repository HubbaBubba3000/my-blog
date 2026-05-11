<script lang="ts">
  let { name, description }: { name: string; description: string } = $props();
</script>

<article class="card">
  <h2 class="card__title">{name}</h2>
  <div class="card__divider"></div>
  <p class="card__description">{description}</p>
  <div class="card__arrow" aria-hidden="true"></div>
</article>

<style>
  .card {
    position: relative;
    width: 200px;
    height: 280px;
    background-color: var(--panel);
    border: 2px solid var(--text);
    border-radius: 20px;
    padding: 15px 30px 30px;
    display: flex;
    flex-direction: column;
    align-items: center;
    box-sizing: border-box;
    color: var(--text);
    font-family: 'Cousine', monospace;
    overflow: hidden; 
    margin: 30px;
  }

  .card__title {
    font-size: 36px;
    font-weight: 700;
    text-align: center;
    margin: 0;
    line-height: 1.1;
  }

  .card__divider {
    width: 180px;
    border-top: 4px solid var(--text);
    margin: 10px 0;
  }

  .card__description {
    font-size: 18px;
    font-weight: 700;
    text-align: center;
    margin: 0;
    flex: 1; /* Растягивает текст, прижимая стрелку к низу */
    word-break: break-word;
  }

  .card__arrow {
    position: absolute;
    bottom: 25px;
    right: 25px;
    width: 30px;
    height: 30px;
    background-color: var(--panel);
    border-right: 12px solid var(--text);
    border-top: 12px solid var(--text);
    border-radius: 12px;
    transform: rotate(45deg);
  }
</style>