<script lang="ts">
  import type { Snippet } from "svelte";
  import { sesi } from "#lib/auth.svelte.ts";

  let { children }: { children: Snippet } = $props();
</script>

<header class="navbar">
  <div class="nav-inner">
    <a href="/" class="brand">
      <span class="dot"></span>
      Kafe Kampus
    </a>
    <nav class="nav-links">
      <a href="/">Beranda</a>
      <a href="/menu">Katalog Menu</a>
      <a href="/admin/menu">Admin</a>
      {#if !sesi.token}
        <a href="/login" class="nav-cta">Masuk</a>
      {/if}
    </nav>
  </div>
</header>

<main class="container">
  {@render children()}
</main>

<style>
  /* ===== Gaya global (berlaku untuk seluruh aplikasi) ===== */
  :global(*) {
    box-sizing: border-box;
  }
  :global(body) {
    margin: 0;
    font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    background: #f7f5f0;
    color: #1f1a17;
  }
  :global(h1, h2, h3) {
    font-family: Georgia, "Times New Roman", serif;
    margin: 0;
  }
  :global(a) {
    color: inherit;
    text-decoration: none;
  }
  :global(.btn-primary) {
    display: inline-block;
    background: #1f1a17;
    color: #fff;
    border: none;
    padding: 10px 18px;
    border-radius: 10px;
    font-weight: 600;
    font-size: 14px;
    cursor: pointer;
  }
  :global(.btn-primary:disabled) {
    opacity: 0.6;
    cursor: not-allowed;
  }
  :global(.btn-secondary) {
    display: inline-block;
    border: 1px solid #1f1a17;
    padding: 9px 18px;
    border-radius: 10px;
    font-weight: 600;
    font-size: 14px;
  }

  /* ===== Navbar ===== */
  .navbar {
    background: #faf8f3;
    border-bottom: 1px solid #e8e2d6;
    position: sticky;
    top: 0;
    z-index: 10;
  }
  .nav-inner {
    max-width: 1100px;
    margin: 0 auto;
    padding: 14px 24px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .brand {
    display: flex;
    align-items: center;
    gap: 8px;
    font-family: Georgia, serif;
    font-weight: 700;
  }
  .dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #8b5e3c;
  }
  .nav-links {
    display: flex;
    gap: 20px;
    align-items: center;
    font-size: 14px;
    color: #6b625a;
  }
  .nav-links a:hover {
    color: #1f1a17;
  }
  .nav-cta {
    background: #1f1a17;
    color: #fff !important;
    padding: 6px 16px;
    border-radius: 999px;
  }
  .container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 32px 24px;
  }
</style>