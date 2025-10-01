<script>
  let { children } = $props();
</script>

<h2 class="custom-heading">
  {@render children()}
</h2>

<style>
  h2.custom-heading {
    font-family: var(--font-family-heading); /* font-heading */
    font-size: 3rem; /* text-h1 (mobile default, se nedan media queries) */
    line-height: 1;
    letter-spacing: -0.02em;

    margin: 0; /* m-0 */
    color: rgba(255, 255, 255, 0.4); /* text-white/40 */

    will-change: transform;
    transition: all 1000ms ease-in-out; /* transition-all duration-1000 ease-in-out */

    padding-left: 2rem; /* px-8 */
    padding-right: 2rem;
    padding-top: 6rem; /* pt-24 */

    opacity: 1; /* opacity-100 */
    transform: translateY(0); /* translate-y-0 */
  }

  /* Responsive paddings */
  @media (min-width: 768px) {
    h2.custom-heading {
      padding-left: 3rem; /* md:px-12 */
      padding-right: 3rem;
    }
  }

  /* Responsive font sizes (text-h1 definition from your utilities) */
  @media (min-width: 320px) {
    h2.custom-heading {
      font-size: 1.5rem;
    }
  }
  @media (min-width: 380px) {
    h2.custom-heading {
      font-size: 2rem;
    }
  }
  @media (min-width: 640px) {
    h2.custom-heading {
      font-size: 4.5rem;
    }
  }
  @media (min-width: 950px) {
    h2.custom-heading {
      font-size: 6rem;
    }
  }
  @media (min-width: 1075px) {
    h2.custom-heading {
      font-size: 7rem;
    }
  }
  @media (min-width: 1490px) {
    h2.custom-heading {
      font-size: 10rem;
    }
  }
  @media (min-width: 1920px) {
    h2.custom-heading {
      font-size: 13rem;
    }
  }
  @media (min-width: 2040px) {
    h2.custom-heading {
      font-size: var(--font-size-h1); /* 14rem */
    }
  }
</style>
