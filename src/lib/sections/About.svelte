<script>
  import PhotoStack from "$lib/cc/PhotoStack.svelte";
  import SectionTitle from "$lib/cc/SectionTitle.svelte";
  let visible = true;
</script>

<section id="about" class="about-section">
  <SectionTitle {visible}>who am i?</SectionTitle>

  <div class="about-container">
    <div class="about-col">
      <div class="about-text">
        <p>
          I'm Esma, a sonic wanderer and 28-year-old Bosnian soul who crash-landed in Austria right
          as the world was shutting its doors to COVID-19. I finished a master's in sound
          design—convinced that university would be my ticket into the music industry (spoiler: it
          wasn't, but hey, at least I can EQ your existential crisis).
        </p>
        <p>
          My music is a love letter to the dancefloor: sometimes it's a raw, emotional confession,
          sometimes it's a sledgehammer to your chest. Always honest, always a little bit extra. I'm
          the co-founder of the viennese collective Fader Friends, TEDx speaker, and the DJ who's
          stuck playing festival pre-openings.
        </p>
        <p>
          My mission? To create moments where time dissolves, and we all synchronize to the
          universal rhythm of love (and maybe a little bit of chaos).
        </p>
        <p>
          I'm still hustling, still dreaming, still figuring it out... maybe one day I'll get to
          live this dream full-time. Until then, I'll keep weaving my story into every set, every
          track, every post. If you're reading this, you're already part of the journey!
        </p>
      </div>
    </div>
    <PhotoStack></PhotoStack>
  </div>
</section>

<style>
  /* ===== Layout ===== */
  .about-section {
    min-height: 100svh;
    height: auto;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .about-container {
    display: flex;
    height: auto;
    align-items: center;
  }
  .about-col {
    width: calc(100% - 700px);
    padding-left: 4rem;
    padding-right: 4rem;
  }

  .about-text {
    display: grid;
    gap: 1.5rem; /* space-y-6 */
    font-size: var(--font-size-paragraph, 1.125rem); /* text-paragraph om variabeln finns */
    line-height: 1.4;
  }

  @media (min-width: 700px) {
    .about-col {
      padding-top: 10rem;
      padding-left: 10rem;
      padding-right: 2rem;
    }
  }

  @media (max-width: 1500px) {
    .about-col {
      padding-top: 2rem;
      padding-left: 2rem;
      width: 100%;
    }
  }
</style>
