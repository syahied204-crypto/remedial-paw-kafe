<script lang="ts">
  import type { Snippet } from "svelte";
  import { goto } from "$app/navigation";
  import { sesi, logout } from "#lib/auth.svelte.ts";

  let { children }: { children: Snippet } = $props();

  $effect(() => {
    if (!sesi.token) {
      goto("/login");
    }
  });
</script>

{#if sesi.token}
  <div class="admin-bar">
    <div class="admin-info">
      <span class="admin-title">Dashboard Admin</span>
      <span class="user-pill">{sesi.user?.email ?? "Admin"}</span>
    </div>
    <button class="btn-logout" onclick={logout}>Keluar</button>
  </div>
  {@render children()}
{:else}
  <p class="redirect-msg">Mengalihkan ke halaman login...</p>
{/if}

<style>
  .admin-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #fff;
    border: 1px solid #ece6da;
    border-radius: 14px;
    padding: 12px 18px;
    margin-bottom: 20px;
  }
  .admin-info {
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .admin-title {
    font-family: Georgia, serif;
    font-weight: 700;
  }
  .user-pill {
    font-size: 12px;
    background: #f3efe7;
    padding: 3px 10px;
    border-radius: 999px;
    color: #6b625a;
  }
  .btn-logout {
    border: 1px solid #e3ddd1;
    background: #fff;
    padding: 6px 14px;
    border-radius: 8px;
    cursor: pointer;
    font: inherit;
    font-size: 13px;
  }
  .btn-logout:hover {
    background: #faf8f3;
  }
  .redirect-msg {
    text-align: center;
    color: #8a8178;
    padding: 48px 0;
  }
</style>