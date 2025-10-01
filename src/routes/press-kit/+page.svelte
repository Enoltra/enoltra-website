<script>
  import SectionTitle from "$lib/cc/SectionTitle.svelte";
  import Footer from "$lib/sections/Footer.svelte";
  import Header from "$lib/sections/Header.svelte";
  let isHeaderVisible = true;
  const navItems = [
    { label: "Home", href: "/" },
    { label: "Artist Bio", href: "#artist-bio" },
    { label: "Discography", href: "#discography" },
    { label: "Fader Friends", href: "#fader-friends" },
    { label: "Press Photos", href: "#press-photos" },
    { label: "Contact", href: "/#contact" },
  ];
</script>

<Header {isHeaderVisible} {navItems} />
<!-- You never sent me the resources to get this done -->
<Footer />

<style>
  /* css goes here */
</style>
