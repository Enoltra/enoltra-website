<script>
  import SectionTitle from "$lib/cc/SectionTitle.svelte";

  const tourData = [
    {
      date: { day: "20", month: "07" },
      name: "La Völlerei Collaboration Edition",
      venue: "Birdhouse x Fader Friends x Hoote",
    },
    {
      date: { day: "03", month: "08" },
      name: "Island & Chill - Female Special",
      venue: "SummerStation, Vienna, AT",
    },
    {
      date: { day: "17", month: "08" },
      name: "Hör ma' Sich on the Beach",
      venue: "Producer Special mit Grätzlsound",
    },
    {
      date: { day: "31", month: "08" },
      name: "Hard Beats in the Heat - Hard Techno",
      venue: "Techno Special mit Technokult",
    },
  ];
</script>

<section id="tour" class="tour-section">
  <SectionTitle>tour dates</SectionTitle>
  <div class="tour-container">
    <div class="tour-wrapper">
      <img
        src="/index/tour/tour-planet.webp"
        alt="Decorative pink planet graphic"
        aria-hidden="true"
        class="tour-planet"
      />
      <div class="tour-card">
        <h3 class="tour-upcoming-title">Upcoming</h3>
        <div class="tour-list">
          {#each tourData as item}
            <div class="tour-item">
              <div class="tour-date">
                <span>{item.date.day}.</span>
                <span>{item.date.month}.</span>
              </div>
              <div class="tour-details">
                <h3 class="tour-name">{item.name}</h3>
                <p class="tour-venue">{item.venue}</p>
              </div>
              <a href="https://www.placeholder.com" class="tour-button"> Get Directions </a>
            </div>
          {/each}
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  .tour-section {
    overflow: hidden;
    min-height: 100svh;
    position: relative;
  }

  .tour-container {
    max-width: 72rem;
    margin: 0 auto;
    padding: 4rem 1rem;
  }

  .tour-wrapper {
    position: relative;
  }

  .tour-planet {
    display: none;
  }
  @media (min-width: 768px) {
    .tour-planet {
      display: block;
      position: absolute;
      z-index: 10;
      width: 44rem;
      height: auto;
      bottom: 0;
      left: 0;
      transform: translateY(10%) translateX(-50%);
    }
  }

  .tour-card {
    position: relative;
    z-index: 20;
    background-color: #a374f5;
    padding: 2rem;
    border-radius: 0.5rem;
  }
  @media (min-width: 768px) {
    .tour-card {
      padding: 3rem;
    }
  }

  .tour-upcoming-title {
    font-family: var(--font-family-heading);
    font-size: var(--font-size-h3);
    text-align: center;
    margin-bottom: 2rem;
  }

  .tour-list {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .tour-item {
    display: grid;
    grid-template-columns: auto 1fr auto;
    gap: 1.5rem;
    align-items: center;
    padding: 1rem 0;
    border-bottom: 2px solid rgba(255, 255, 255, 0.2);
  }

  .tour-date {
    font-family: var(--font-family-heading);
    color: var(--color-highlight-green);
    font-size: var(--font-size-h4);
  }
  .tour-date span {
    display: block;
  }

  .tour-details .tour-name {
    font-family: var(--font-family-heading);
    font-size: var(--font-size-h4);
  }
  .tour-details .tour-venue {
    color: rgba(255, 255, 255, 0.8);
  }

  .tour-button {
    border: 2px solid white;
    color: white;
    font-family: var(--font-family-body);
    font-weight: bold;
    padding: 0.5rem 1.5rem;
    border-radius: 9999px;
    text-decoration: none;
    transition:
      background-color 0.3s,
      color 0.3s;
  }
  .tour-button:hover {
    background-color: white;
    color: var(--color-primary-blue);
  }
</style>
