<script>
  import SectionTitle from "$lib/cc/SectionTitle.svelte";
</script>

<section id="contact">
  <SectionTitle>Contact</SectionTitle>
  <div class="contact-wrapper">
    <img
      src="/index/contact/contact-phone.webp"
      alt="Retro flip phone graphic"
      class="contact-phone"
    />

    <div class="contact-box">
      <h3>Get in Touch</h3>
      <form action="mailto:enoltra.live@outlook.com" method="post" encType="text/plain">
        <input type="email" name="email" placeholder="enter your e-mail" required />
        <input type="text" name="subject" placeholder="subject line" required />
        <textarea name="message" rows="5" placeholder="your message" required></textarea>
        <div class="form-actions">
          <button type="submit">Send</button>
        </div>
      </form>
    </div>
  </div>
</section>

<style>
  /* === Section === */
  #contact {
    min-height: 100svh;
    overflow: hidden;
    position: relative;
  }

  /* === Wrapper === */
  .contact-wrapper {
    position: relative;
    max-width: 42rem; /* 672px */
    margin: 0 auto;
    padding-top: 2.5rem;
  }

  /* === Phone graphic === */
  .contact-phone {
    display: none;
  }

  @media (min-width: 768px) {
    .contact-phone {
      display: block;
      position: absolute;
      z-index: 20;
      width: 15rem; /* 240px */
      height: auto;
      top: 50%;
      left: -8rem; /* -128px */
      transform: translateY(-50%) rotate(-25deg);
    }
  }

  /* === Contact Box === */
  .contact-box {
    position: relative;
    z-index: 10;
    background: #fff;
    color: var(--color-primary-blue);
    padding: 2rem;
    border-radius: 0.5rem;
  }

  @media (min-width: 768px) {
    .contact-box {
      padding: 3rem;
    }
  }

  .contact-box h3 {
    font-family: var(--font-family-heading);
    font-size: var(--font-size-h3);
    margin-bottom: 1.5rem;
    text-align: center;
    color: #000;
  }

  /* === Form === */
  .contact-box form {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  .contact-box input,
  .contact-box textarea {
    width: 100%;
    background: transparent;
    border: 2px solid #c084fc; /* purple-400 */
    padding: 0.75rem 1.5rem;
    border-radius: 9999px;
    font-family: var(--font-family-body);
    font-size: var(--font-size-paragraph);
    color: #9333ea; /* purple-600 */
  }

  .contact-box textarea {
    border-radius: 1rem;
    resize: none;
  }

  .contact-box input::placeholder,
  .contact-box textarea::placeholder {
    color: #c084fc;
  }

  .contact-box input:focus,
  .contact-box textarea:focus {
    outline: none;
    border-color: var(--color-primary-blue);
  }

  /* === Button === */
  .form-actions {
    text-align: center;
  }

  .contact-box button {
    background: transparent;
    border: 2px solid #000;
    color: #000;
    font-family: var(--font-family-body);
    font-size: var(--font-size-button);
    font-weight: 700;
    padding: 0.75rem 3rem;
    border-radius: 9999px;
    cursor: pointer;
    transition:
      background-color 0.2s,
      color 0.2s;
  }

  .contact-box button:hover {
    background: #000;
    color: #fff;
  }
</style>
