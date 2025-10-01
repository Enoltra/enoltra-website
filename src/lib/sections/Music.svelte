<!--- file: src/lib/sections/Music.svelte --->
<script>
  import SectionTitle from "$lib/cc/SectionTitle.svelte";
  const releases = [
    {
      img: "/index/music/release1.webp",
      title: "M.I.A. (Enoltra Remix)",
      artist: "Box of Beats",
      link: "https://enoltralive.bandcamp.com/track/box-of-beats-mia-enoltra-remix",
      buttonText: "Get on Bandcamp",
      rotation: "rotation-1",
    },
    {
      img: "/index/music/release2.webp",
      title: "Bye Bye Bye (Enoltra Bootleg)",
      artist: "N*SYNC",
      link: "https://enoltralive.bandcamp.com/track/nsync-bye-bye-bye-enoltra-bootleg",
      buttonText: "Free Download",
      rotation: "rotation-2",
    },
    {
      img: "/index/music/release3.webp",
      title: "M.I.A. (Enoltra Remix)",
      artist: "Box of Beats",
      link: "https://enoltralive.bandcamp.com/track/box-of-beats-mia-enoltra-remix",
      buttonText: "Get on Bandcamp",
      rotation: "rotation-3",
    },
  ];

  let { isHeroVisible } = $props();
  let visible = $derived(!isHeroVisible);
</script>

<section id="releases" class="releases-section">
  <SectionTitle {visible}>latest releases</SectionTitle>
  <div class="releases-container">
    {#each releases as release, index}
      <div class="card-wrapper">
        <div class={`release-card ${release.rotation}`}>
          <div class="card-content">
            <img src={release.img} alt={release.title} loading="lazy" class="release-image" />
            <h3 class="release-title">{release.title}</h3>
            <a href={release.link} target="_blank" rel="noopener noreferrer" class="release-button"
              >{release.buttonText}</a
            >
          </div>
        </div>
      </div>
    {/each}
  </div>
</section>

<style>
  /* ==== Base Styles ==== */

  .releases-section {
    display: flex;
    flex-direction: column;
    min-height: 100svh;
    justify-content: center;
  }

  .releases-container {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding-top: 2.5rem;
    padding-bottom: 2.5rem;
  }

  .card-wrapper {
    transition: all 0.5s ease;
  }

  .card-wrapper.hidden {
    opacity: 0;
    transform: translateY(2rem) scale(0.95);
  }

  .card-wrapper.visible {
    opacity: 1;
  }

  .release-card {
    width: 100%;
    text-align: center;
    transition: all 0.3s ease-in-out;
    transform-origin: center;
  }

  .release-card:hover {
    transform: rotate(0deg) !important;
    z-index: 20;
    scale: 1.05;
  }

  .card-content {
    background-color: var(--color-primary-blue);
    padding: 1.5rem;
    border-radius: 0.5rem;
    box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
    transition: all 0.3s ease-in-out;
  }

  .release-card:hover .card-content {
    box-shadow: var(--box-shadow-highlight-green);
  }

  .release-image {
    width: 100%;
    aspect-ratio: 1;
    object-fit: cover;
    margin-bottom: 1rem;
    border-radius: 0.375rem;
  }

  .release-title {
    font-family: var(--font-family-heading);
    margin-bottom: 1rem;
    color: white;
  }

  .release-button {
    display: inline-block;
    background-color: transparent;
    border: 2px solid white;
    color: white;
    font-family: var(--font-family-body);
    font-weight: bold;
    font-size: var(--font-size-button);
    padding: 0.5rem 2rem;
    border-radius: 9999px;
    text-decoration: none;
    transition: all 0.3s ease;
  }

  .release-button:hover {
    background-color: white;
    color: var(--color-primary-blue);
  }

  /* ==== Media Queries ==== */

  @media (min-width: 768px) {
    .releases-container {
      flex-direction: row;
      gap: 2.5rem;
    }
    .release-card {
      max-width: 28rem;
    }
  }

  @media (max-width: 768px) {
    .releases-container {
      gap: 2.5rem;
      flex-wrap: wrap;
      padding-left: 2rem;
      padding-right: 2rem;
    }

    .card-wrapper {
      flex: 0 0 50%;
    }
  }

  @media (min-width: 768px) and (max-width: 1500px) {
    .releases-container {
      flex-wrap: wrap;
      justify-content: center;
    }

    .card-wrapper {
      flex: 0 0 calc(50% - 2.5rem); /* Two per row with gap compensation */
      box-sizing: border-box;
      display: flex;
      justify-content: center;
    }
  }

  @media (min-width: 1200px) {
  }

  @media (min-width: 1920px) {
    .releases-container {
      flex-direction: row;
      padding-top: 10rem;
      gap: 0;
    }

    .rotation-1 {
      transform: rotate(-8deg);
    }

    .rotation-2 {
      transform: rotate(2deg);
    }

    .rotation-3 {
      transform: rotate(45deg);
    }
  }
</style>
