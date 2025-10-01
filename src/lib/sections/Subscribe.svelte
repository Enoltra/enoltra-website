<script>
  import SectionTitle from "$lib/cc/SectionTitle.svelte";
</script>

<section id="subscribe">
  <SectionTitle>Subscribe</SectionTitle>
  <div class="subscribe-wrapper">
    <img
      src="/index/subscribe/subscribe-art.webp"
      alt="Psychedelic Art"
      loading="lazy"
      class="subscribe-art"
    />

    <div class="subscribe-box">
      <h3 class="font-heading text-h3">Subscribe to my Newsletter :)</h3>
      <p>
        If you want to be the first to hear about new releases, freebies, tour dates, personal
        stories and special announcements, I would be super-happy to have you aboard 💜
      </p>
      <form action="mailto:enoltra.live@outlook.com" method="post" encType="text/plain">
        <input type="email" name="email" placeholder="enter your e-mail" required />
        <button type="submit" class="font-body">Be part of the tribe</button>
      </form>
    </div>
  </div>
</section>

<style>
  /* CSS Custom Properties for easier maintenance */
  :root {
    --section-padding-mobile: 2rem;
    --section-padding-tablet: 3rem;
    --section-padding-desktop: 4rem;
    --box-padding-mobile: 1.5rem;
    --box-padding-tablet: 2.5rem;
    --box-padding-desktop: 3rem;
    --max-content-width: 1200px;
    --border-radius: 0.75rem;
    --transition: all 0.3s ease;
    --purple-light: #c084fc;
    --purple-dark: #9333ea;
    --primary-blue: var(--color-primary-blue, #2563eb);
  }

  /* === Section === */
  #subscribe {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    flex-direction: column;
    position: relative;
    overflow: hidden;
  }

  /* === Wrapper === */
  .subscribe-wrapper {
    position: relative;
    width: 100%;
    max-width: var(--max-content-width);
    margin: 0 auto;
    padding: var(--section-padding-mobile);
  }

  /* === Art Image === */
  .subscribe-art {
    display: none;
    pointer-events: none; /* Prevent interaction issues */
  }

  /* === Subscribe Box === */
  .subscribe-box {
    position: relative;
    z-index: 10;
    background: #fff;
    color: var(--primary-blue);
    padding: var(--box-padding-mobile);
    border-radius: var(--border-radius);
    text-align: center;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
    transition: var(--transition);
  }

  .subscribe-box:hover {
    transform: translateY(-2px);
    box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
  }

  .subscribe-box h3 {
    font-family: var(--font-family-heading);
    font-size: clamp(1.5rem, 4vw, 2rem); /* Responsive font size */
    margin-bottom: 1rem;
    color: #000;
    line-height: 1.2;
  }

  .subscribe-box p {
    margin-bottom: 2rem;
    max-width: min(100%, 28rem);
    margin-left: auto;
    margin-right: auto;
    font-family: var(--font-family-body);
    font-size: clamp(0.9rem, 2.5vw, 2rem);
    line-height: 1.6;
    color: #555;
  }

  /* === Form === */
  .subscribe-box form {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    max-width: min(100%, 28rem);
    margin: 0 auto;
  }

  .subscribe-box input {
    width: 100%;
    background: transparent;
    border: 2px solid var(--purple-light);
    color: var(--purple-dark);
    font-family: var(--font-family-body);
    font-size: 1rem;
    padding: 0.875rem 1.5rem;
    border-radius: 50px;
    transition: var(--transition);
  }

  .subscribe-box input::placeholder {
    color: var(--purple-light);
  }

  .subscribe-box input:focus {
    outline: none;
    border-color: var(--primary-blue);
    box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
  }

  .subscribe-box button {
    background: transparent;
    border: 2px solid #000;
    color: #000;
    font-weight: 700;
    font-size: 1rem;
    padding: 0.875rem 2rem;
    border-radius: 50px;
    cursor: pointer;
    transition: var(--transition);
    white-space: nowrap;
  }

  .subscribe-box button:hover,
  .subscribe-box button:focus {
    background: #000;
    color: #fff;
    transform: translateY(-1px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  }

  .subscribe-box button:active {
    transform: translateY(0);
  }

  /* === Tablet Styles === */
  @media (min-width: 640px) {
    .subscribe-box form {
      flex-direction: row;
      align-items: stretch;
    }

    .subscribe-box input {
      flex: 1;
      min-width: 0; /* Prevent input from overflowing */
    }

    .subscribe-box button {
      flex-shrink: 0;
    }
  }

  @media (min-width: 768px) {
    .subscribe-wrapper {
      padding: var(--section-padding-tablet);
    }

    .subscribe-box {
      padding: var(--box-padding-tablet);
    }

    .subscribe-art:hover {
      transform: rotate(18deg) scale(1.05);
    }
  }

  /* === Desktop Styles === */
  @media (min-width: 1024px) {
    .subscribe-wrapper {
      padding: var(--section-padding-desktop);
    }

    .subscribe-box {
      padding: var(--box-padding-desktop);
    }

    .subscribe-art {
      width: 16rem;
      top: -4rem;
      right: -6rem;
    }
  }

  /* === Large Desktop === */
  @media (min-width: 1200px) {
    .subscribe-art {
      width: 18rem;
      top: -5rem;
      right: -7rem;
    }
  }

  @media (min-width: 1500px) {
    .subscribe-art {
      display: block;
      position: absolute;
      z-index: 20;
      width: clamp(12rem, 20vw, 16rem);
      height: auto;
      top: clamp(-3rem, -8vw, -4rem);
      right: clamp(-4rem, -10vw, -6rem);
      transform: rotate(15deg);
      opacity: 0.9;
      transition: var(--transition);
    }
  }

  /* === Accessibility & Motion Preferences === */
  @media (prefers-reduced-motion: reduce) {
    .subscribe-box,
    .subscribe-art,
    .subscribe-box input,
    .subscribe-box button {
      transition: none;
    }

    .subscribe-box:hover {
      transform: none;
    }

    .subscribe-art:hover {
      transform: rotate(15deg);
    }

    .subscribe-box button:hover {
      transform: none;
    }
  }

  /* === High Contrast Mode === */
  @media (prefers-contrast: high) {
    .subscribe-box {
      border: 2px solid #000;
    }

    .subscribe-box input {
      border-color: #000;
    }

    .subscribe-box input:focus {
      border-color: #000;
      box-shadow: 0 0 0 3px #000;
    }
  }

  /* === Small Mobile Optimization === */
  @media (max-width: 320px) {
    .subscribe-wrapper {
      padding: 1rem;
    }

    .subscribe-box {
      padding: 1rem;
    }

    .subscribe-box form {
      gap: 0.75rem;
    }

    .subscribe-box input,
    .subscribe-box button {
      padding: 0.75rem 1rem;
    }
  }
</style>
