<script>
  import SectionTitle from "$lib/cc/SectionTitle.svelte";
  import Footer from "$lib/sections/Footer.svelte";
  import Header from "$lib/sections/Header.svelte";
  let isHeaderVisible = true;
  const navItems = [
    { label: "Home", href: "/" },
    { label: "Presskit", href: "/press-kit" },
    { label: "Contact", href: "/#contact" },
  ];
</script>

<Header {isHeaderVisible} {navItems} />
<SectionTitle>Privacy Policy</SectionTitle>
<!-- I can't copy and paste your privacy policy so I leave this for you to fill in -->
<Footer />

<style>
  /* css goes here */
</style>
