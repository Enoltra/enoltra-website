<script>
  import Header from "$lib/sections/Header.svelte";
  import Hero from "$lib/sections/Hero.svelte";
  import StaticBackground from "$lib/cc/StaticBackground.svelte";
  import StickyTitle from "$lib/cc/StickyTitle.svelte";
  import Music from "$lib/sections/Music.svelte";
  import About from "$lib/sections/About.svelte";
  import Tour from "$lib/sections/Tour.svelte";
  import Subscribe from "$lib/sections/Subscribe.svelte";
  import Contact from "$lib/sections/Contact.svelte";
  import Footer from "$lib/sections/Footer.svelte";

  const navItems = [
    { label: "Music", href: "#releases" },
    { label: "About", href: "#about" },
    { label: "Dates", href: "#tour" },
    { label: "Newsletter", href: "#subscribe" },
    { label: "Press Kit", href: "/press-kit" },
    { label: "Contact", href: "#contact" },
  ];

  let isHeaderVisible = $state(false);
  let isHeroVisible = $state(true);

  function scrollHandler() {
    isHeroVisible = window.scrollY < window.innerHeight * 0.8;
    isHeaderVisible = window.scrollY > window.innerHeight * 0.8;
  }

  $effect(() => {
    scrollHandler();
    window.addEventListener("scroll", scrollHandler);
    return () => window.removeEventListener("scroll", scrollHandler);
  });
</script>

<Header {isHeaderVisible} {navItems} />
<StaticBackground />
<Hero bind:isHeroVisible />

<Music />
<About />
<Tour />
<Subscribe />
<Contact />
<Footer />
