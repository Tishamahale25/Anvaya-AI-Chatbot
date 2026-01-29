<script>
  import "../app.css";
</script>

<main class="flex flex-col items-center justify-start min-h-screen text-center bg-gradient-to-b from-[#fff9f3] to-[#ffe8c7]">
  <!-- 🕉️ Header -->
  <header class="w-full sticky top-0 z-50 bg-[#fff9f3]/80 backdrop-blur-md shadow-sm py-4">
    <div class="flex flex-col items-center">
      <h1 class="text-4xl font-heading text-[#e97814] tracking-wide">🕉️ ANVAYA AI</h1>
      <h2 class="text-lg italic text-[#7a4d0b] mb-3">Where Curiosity Meets Consciousness</h2>
    </div>

    <!-- 🧭 Navigation Bar -->
    <nav class="flex justify-center gap-10 text-[#7a4d0b] font-medium text-lg">
      <a href="/" class="hover:text-[#e97814] transition-colors duration-300">Home</a>
      <a href="/about" class="hover:text-[#e97814] transition-colors duration-300">About</a>
      <a href="/shlokas" class="hover:text-[#e97814] transition-colors duration-300">Shlokas</a>
    </nav>
  </header>

  <!-- 🪔 Page Content Slot -->
  <section class="flex-grow flex flex-col items-center justify-center w-full px-4">
    <slot />
  </section>

  <!-- 🪶 Footer -->
  <footer class="mt-8 mb-6 text-sm text-[#8c6b3e]">
    🪶 Designed with devotion by Vaishnavi and Tisha | ANVAYA AI © 2025
  </footer>
</main>

<style>
  main {
    font-family: "Inter", sans-serif;
  }

  header h1 {
    font-family: "Playfair Display", serif;
  }

  nav a {
    text-decoration: none;
    position: relative;
  }

  nav a::after {
    content: "";
    position: absolute;
    width: 0%;
    height: 2px;
    bottom: -2px;
    left: 0;
    background-color: #e97814;
    transition: width 0.3s ease-in-out;
  }

  nav a:hover::after {
    width: 100%;
  }
</style>
