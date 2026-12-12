<script lang="ts">
  import { goto } from "$app/navigation";
  import { simpanSesi } from "#lib/auth.svelte.ts";

  const API_URL = import.meta.env.VITE_API_URL || "http://localhost:4000/api";

  let email = $state("");
  let password = $state("");
  let pesan = $state("");
  let mengirim = $state(false);

  async function kirim(event: SubmitEvent) {
    event.preventDefault();
    pesan = "";
    mengirim = true;

    try {
      const respons = await fetch(`${API_URL}/auth/login`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ email, password }),
      });
      const isi = await respons.json();

      if (!respons.ok || !isi.success) {
        pesan = isi.message ?? "Login gagal.";
        return;
      }

      simpanSesi(isi.data.token, { email });
      goto("/admin/menu");
    } catch {
      pesan = "Tidak dapat terhubung ke server API.";
    } finally {
      mengirim = false;
    }
  }
</script>

<div class="auth-wrap">
  <div class="auth-card">
    <div class="auth-head">
      <h1>Masuk Admin</h1>
      <p>Gunakan akun kasir atau pengelola untuk mengatur menu & stok.</p>
    </div>

    <form onsubmit={kirim} class="form-login">
      <label>
        Email
        <input type="email" bind:value={email} placeholder="admin@kafe.com" required />
      </label>
      <label>
        Password
        <input type="password" bind:value={password} placeholder="••••••••" required />
      </label>
      <button type="submit" class="btn-primary btn-submit" disabled={mengirim}>
        {mengirim ? "Memproses..." : "Masuk ke Dashboard"}
      </button>
    </form>

    {#if pesan}
      <p class="galat">{pesan}</p>
    {/if}
  </div>
</div>

<style>
  .auth-wrap {
    display: flex;
    justify-content: center;
    padding-top: 48px;
  }
  .auth-card {
    width: 100%;
    max-width: 380px;
    background: #fff;
    border: 1px solid #ece6da;
    border-radius: 16px;
    padding: 28px;
    box-shadow: 0 8px 24px rgba(31, 26, 23, 0.05);
  }
  .auth-head h1 {
    font-size: 24px;
  }
  .auth-head p {
    margin: 6px 0 20px;
    font-size: 13px;
    color: #8a8178;
  }
  .form-login {
    display: flex;
    flex-direction: column;
    gap: 14px;
  }
  label {
    display: flex;
    flex-direction: column;
    gap: 6px;
    font-size: 13px;
    color: #6b625a;
  }
  input {
    padding: 10px 12px;
    border: 1px solid #e3ddd1;
    border-radius: 10px;
    font: inherit;
    font-size: 14px;
  }
  .btn-submit {
    width: 100%;
    margin-top: 6px;
  }
  .galat {
    margin: 14px 0 0;
    padding: 10px 12px;
    background: #fdeaea;
    color: #b42318;
    border-radius: 10px;
    font-size: 13px;
  }
</style>