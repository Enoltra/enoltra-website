<script>
  let { isHeaderVisible = false, navItems = {} } = $props();

  let isMobileMenuOpen = $state(false);

  const socialIcons = [
    {
      href: "https://www.youtube.com/@Enoltra",
      src: `/socials/icon-youtube.svg`,
      alt: "YouTube",
      className: "h-7",
    },
    {
      href: "https://www.tiktok.com/@enoltra.live",
      src: `/socials/icon-tiktok.svg`,
      alt: "TikTok",
      className: "h-6",
    },
    {
      href: "https://www.instagram.com/enoltralive/",
      src: `/socials/icon-instagram.svg`,
      alt: "Instagram",
      className: "h-6",
    },
    {
      href: "https://enoltralive.bandcamp.com",
      src: `/socials/icon-bandcamp.svg`,
      alt: "Bandcamp",
      className: "h-6",
    },
  ];

  function toggleMobileMenu() {
    isMobileMenuOpen = !isMobileMenuOpen;
  }

  function closeMobileMenu() {
    isMobileMenuOpen = false;
  }
</script>

<header
  class="fixed top-0 left-0 right-0 z-50 transition-all duration-500 ease-in-out"
  class:opacity-100={isHeaderVisible}
  class:translate-y-0={isHeaderVisible}
  class:opacity-0={!isHeaderVisible}
  class:-translate-y-full={!isHeaderVisible}
  class:pointer-events-none={!isHeaderVisible}
>
  <!-- Main header bar -->
  <div class="flex justify-between items-center py-4 px-4 sm:px-6 md:px-8 lg:px-12">
    <!-- Logo and social icons -->
    <div class="flex items-center gap-3 sm:gap-4">
      <a href="/" class="flex-shrink-0">
        <img src="/logo-symbol.svg" alt="Enoltra Logo Symbol" class="h-8 sm:h-10" />
      </a>
      <!-- Social icons - hidden on mobile, visible on tablet+ -->
      <div class="hidden sm:flex items-center gap-3 md:gap-4 pl-2 md:pl-4">
        {#each socialIcons as { href, src, alt, className }}
          <a
            {href}
            target="_blank"
            rel="noopener noreferrer"
            class="opacity-80 hover:opacity-100 transition-opacity duration-200"
          >
            <img {src} {alt} class={className} />
          </a>
        {/each}
      </div>
    </div>

    <!-- Desktop navigation -->
    <nav class="hidden lg:flex items-center">
      {#each navItems as { label, href }}
        <div class="px-1 xl:px-2">
          <a
            {href}
            class="group relative font-heading text-menu px-3 xl:px-4 py-2 transition-colors duration-300 ease-in-out text-highlight-green hover:text-primary-blue"
          >
            <span class="relative z-10">{label}</span>
            <span
              class="absolute inset-0 bg-highlight-green rounded-full transition-transform duration-300 ease-in-out z-0 scale-0 group-hover:scale-100"
            ></span>
          </a>
        </div>
      {/each}
    </nav>

    <!-- Mobile menu button -->
    <button
      class="lg:hidden flex flex-col justify-center items-center w-8 h-8 space-y-1 focus:outline-none focus:ring-2 focus:ring-highlight-green focus:ring-opacity-50 rounded-md"
      onclick={toggleMobileMenu}
      aria-label="Toggle mobile menu"
    >
      <span
        class="block w-6 h-0.5 bg-highlight-green transition-all duration-300 ease-in-out"
        class:rotate-45={isMobileMenuOpen}
        class:translate-y-2={isMobileMenuOpen}
      ></span>
      <span
        class="block w-6 h-0.5 bg-highlight-green transition-all duration-300 ease-in-out"
        class:opacity-0={isMobileMenuOpen}
      ></span>
      <span
        class="block w-6 h-0.5 bg-highlight-green transition-all duration-300 ease-in-out"
        class:-rotate-45={isMobileMenuOpen}
        class:-translate-y-2={isMobileMenuOpen}
      ></span>
    </button>
  </div>

  <!-- Mobile menu overlay -->
  {#if isMobileMenuOpen}
    <div
      class="lg:hidden absolute top-full left-0 right-0 bg-black/95 backdrop-blur-md border-t border-highlight-green/20"
    >
      <!-- Mobile navigation -->
      <nav class="px-4 py-6">
        <div class="flex flex-col space-y-4">
          {#each navItems as { label, href }}
            <a
              {href}
              onclick={closeMobileMenu}
              class="font-heading text-lg px-4 py-3 text-highlight-green hover:text-primary-blue hover:bg-highlight-green/10 rounded-lg transition-all duration-200 ease-in-out"
            >
              {label}
            </a>
          {/each}
        </div>

        <!-- Mobile social icons -->
        <div
          class="flex items-center justify-center gap-6 mt-8 pt-6 border-t border-highlight-green/20 sm:hidden"
        >
          {#each socialIcons as { href, src, alt, className }}
            <a
              {href}
              target="_blank"
              rel="noopener noreferrer"
              class="opacity-80 hover:opacity-100 transition-opacity duration-200"
            >
              <img {src} {alt} class={className} />
            </a>
          {/each}
        </div>
      </nav>
    </div>
  {/if}
</header>

<!-- Overlay to close mobile menu when clicking outside -->
{#if isMobileMenuOpen}
  <button
    class="fixed inset-0 z-40 lg:hidden bg-transparent cursor-default"
    onclick={closeMobileMenu}
    aria-label="Close mobile menu"
    aria-hidden="true"
    tabindex="-1"
  ></button>
{/if}
