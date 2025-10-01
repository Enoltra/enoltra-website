<script>
  import SectionTitle from "$lib/cc/SectionTitle.svelte";
  let visible = true;
</script>

<div class="collage">
  <div class="photo photo--one">
    <div class="identifier">1</div>
    <img
      src="/index/about/about-photo.webp"
      alt="Enoltra at a music event"
      loading="lazy"
      class="photo-img"
    />
  </div>
  <div class="photo photo--two">
    <div class="identifier">2</div>
    <img
      src="/index/about/about-photo2.webp"
      alt="Enoltra with neon UV face paint"
      loading="lazy"
      class="photo-img"
    />
  </div>
  <div class="photo photo--three">
    <div class="identifier">3</div>
    <img
      src="/index/about/about-photo3.webp"
      alt="Enoltra cosplaying with a lightsaber"
      loading="lazy"
      class="photo-img"
    />
  </div>
</div>

<style>
  .collage {
    width: 700px;
    height: fit-content;
    position: relative;
    --y: -200px;
  }

  .photo {
    position: absolute;
  }

  .photo--one {
    width: 400px;
    right: 0;
    transform: rotate(-14deg);
    z-index: 3;
    top: calc(var(--y) - 200px);
  }

  .photo--two {
    width: 300px;
    right: 350px;
    top: calc(var(--y) - 50px);
    z-index: 1;
    transform: rotate(12deg);
  }

  .photo--three {
    right: -50px;
    top: calc(var(--y) + 200px);
    width: 500px;
    z-index: 0;
  }

  /*Helper while developing*/
  .identifier {
    /* position: absolute;
    top: 0;
    left: 0;
    width: 50px;
    height: 50px;
    font-size: 25px;
    font-weight: 900;
    display: grid;
    justify-content: center; */
    display: none;
  }

  @media (max-width: 1500px) {
    .collage {
      display: none;
    }
  }
</style>
