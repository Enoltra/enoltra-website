<script>
  let logoOpacity = $state(1);
  let arrowOpacity = $state(1);

  function updateOpacities() {
    const heroHeight = window.innerHeight;
    logoOpacity = Math.max(0, 1 - window.scrollY / (heroHeight * 0.6));
    arrowOpacity = window.scrollY < 50 ? 1 : 0;
  }

  $effect(() => {
    updateOpacities();
    window.addEventListener("scroll", updateOpacities);
    return () => window.removeEventListener("scroll", updateOpacities);
  });
</script>

<section id="home" class="h-screen snap-start">
  <div
    class="fixed top-0 left-0 h-screen w-screen flex flex-col justify-center items-center -z-1"
    style:opacity={logoOpacity}
  >
    <div
      class="absolute inset-0 w-full h-full bg-cover bg-center"
      style="background-image: url('/index/hero/enoltra-cover.webp');"
    ></div>
    <div class="z-10 flex flex-col items-center px-4">
      <img
        src="/index/hero/logo.png"
        alt="Enoltra Logo"
        class="max-w-[90vw] h-auto animate-blur-in"
      />
    </div>
  </div>

  <div
    class="absolute bottom-10 left-1/2 -translate-x-1/2 transition-opacity duration-300"
    style:opacity={arrowOpacity}
    style:pointer-events={arrowOpacity > 0 ? "auto" : "none"}
  >
    <a href="#music" aria-label="Scroll to music section" class="block animate-bounce">
      <svg
        class="w-16 h-16 text-white"
        fill="none"
        stroke-linecap="round"
        stroke-linejoin="round"
        stroke-width="2"
        viewBox="0 0 24 24"
        stroke="currentColor"
      >
        <path d="M19 14l-7 7m0 0l-7-7m7 7V3"></path>
      </svg>
    </a>
  </div>
</section>
