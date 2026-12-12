<script lang="ts">
  import { onMount } from "svelte";
  import {
    listMenu,
    createMenu,
    updateMenu,
    deleteMenu,
    ApiError,
    type Menu,
    type KategoriMenu,
  } from "#lib/api.ts";

  let daftarMenu = $state<Menu[]>([]);
  let memuat = $state(true);
  let mengirim = $state(false);
  let pesan = $state("");
  let galatField = $state<{ field: string; message: string }[]>([]);

  let editId = $state<number | null>(null);
  let nama = $state("");
  let kategori = $state<KategoriMenu>("Kopi");
  let harga = $state(15000);
  let stok = $state(10);

  async function muat() {
    memuat = true;
    try {
      daftarMenu = await listMenu();
    } catch (e) {
      pesan = e instanceof ApiError ? e.message : "Gagal memuat daftar menu.";
    } finally {
      memuat = false;
    }
  }

  onMount(muat);

  function resetForm() {
    editId = null;
    nama = "";
    kategori = "Kopi";
    harga = 15000;
    stok = 10;
    galatField = [];
  }

  function mulaiEdit(item: Menu) {
    editId = item.id;
    nama = item.nama;
    kategori = item.kategori;
    harga = item.harga;
    stok = item.stok;
    pesan = "";
    galatField = [];
  }

  async function simpan(event: SubmitEvent) {
    event.preventDefault();
    mengirim = true;
    pesan = "";
    galatField = [];

    const payload = {
      nama,
      kategori,
      harga: Number(harga),
      stok: Number(stok),
    };

    try {
      if (editId !== null) {
        await updateMenu(editId, payload);
        pesan = "Menu berhasil diperbarui.";
      } else {
        await createMenu(payload);
        pesan = "Menu baru berhasil ditambahkan.";
      }
      resetForm();
      await muat();
    } catch (e) {
      if (e instanceof ApiError) {
        pesan = e.message;
        galatField = e.errors;
      } else {
        pesan = "Terjadi kesalahan tak terduga.";
      }
    } finally {
      mengirim = false;
    }
  }

  async function hapus(id: number) {
    if (!confirm("Yakin ingin menghapus menu ini?")) return;
    pesan = "";
    try {
      await deleteMenu(id);
      if (editId === id) resetForm();
      pesan = "Menu berhasil dihapus.";
      await muat();
    } catch (e) {
      pesan = e instanceof ApiError ? e.message : "Gagal menghapus menu.";
    }
  }
</script>

<div class="admin-grid">
  <section class="panel form-panel">
    <h2>{editId !== null ? `Edit Menu #${editId}` : "Tambah Menu"}</h2>

    <form onsubmit={simpan} novalidate class="form-menu">
      <label>
        Nama Menu
        <input type="text" bind:value={nama} placeholder="Contoh: Es Kopi Susu" />
      </label>

      <label>
        Kategori
        <select bind:value={kategori}>
          <option value="Kopi">Kopi</option>
          <option value="Non-Kopi">Non-Kopi</option>
          <option value="Makanan">Makanan</option>
        </select>
      </label>

      <div class="row-2">
        <label>
          Harga (Rp)
          <input type="number" bind:value={harga} />
        </label>
        <label>
          Stok
          <input type="number" bind:value={stok} />
        </label>
      </div>

      <div class="aksi-form">
        <button type="submit" class="btn-primary" disabled={mengirim}>
          {#if mengirim}
            Menyimpan...
          {:else if editId !== null}
            Simpan Perubahan
          {:else}
            Tambah Menu
          {/if}
        </button>
        {#if editId !== null}
          <button type="button" class="btn-ghost" onclick={resetForm}>Batal</button>
        {/if}
      </div>
    </form>

    {#if pesan}
      <p class="pesan" class:is-error={galatField.length > 0}>{pesan}</p>
    {/if}

    {#if galatField.length > 0}
      <ul class="galat">
        {#each galatField as g (g.field + g.message)}
          <li><strong>{g.field}</strong>: {g.message}</li>
        {/each}
      </ul>
    {/if}
  </section>

  <section class="panel table-panel">
    <div class="panel-head">
      <h2>Daftar Menu</h2>
      <span class="count">{daftarMenu.length} item</span>
    </div>

    {#if memuat}
      <p class="muted">Memuat data menu...</p>
    {:else if daftarMenu.length === 0}
      <p class="muted">Belum ada menu di database.</p>
    {:else}
      <div class="table-wrap">
        <table class="tabel-menu">
          <thead>
            <tr>
              <th>Menu</th>
              <th>Harga</th>
              <th>Stok</th>
              <th class="right">Aksi</th>
            </tr>
          </thead>
          <tbody>
            {#each daftarMenu as item (item.id)}
              <tr class:editing={editId === item.id}>
                <td>
                  <div class="item-name">{item.nama}</div>
                  <div class="item-cat">{item.kategori}</div>
                </td>
                <td class="nowrap">Rp {item.harga.toLocaleString("id-ID")}</td>
                <td>
                  <span class="stok-tag" class:habis={item.stok === 0}>
                    {item.stok}
                  </span>
                </td>
                <td class="aksi-kolom">
                  <button class="btn-sm" onclick={() => mulaiEdit(item)}>Edit</button>
                  <button class="btn-sm danger" onclick={() => hapus(item.id)}>Hapus</button>
                </td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>
    {/if}
  </section>
</div>

<style>
  .admin-grid {
    display: grid;
    grid-template-columns: 340px 1fr;
    gap: 20px;
    align-items: start;
  }
  @media (max-width: 800px) {
    .admin-grid {
      grid-template-columns: 1fr;
    }
  }
  .panel {
    background: #fff;
    border: 1px solid #ece6da;
    border-radius: 14px;
    padding: 20px;
  }
  h2 {
    font-size: 20px;
    margin-bottom: 16px;
  }
  .form-menu {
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
  input,
  select {
    padding: 9px 12px;
    border: 1px solid #e3ddd1;
    border-radius: 10px;
    font: inherit;
    font-size: 14px;
    background: #fff;
    width: 100%;
  }
  .row-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }
  .aksi-form {
    display: flex;
    gap: 8px;
  }
  .aksi-form .btn-primary {
    flex: 1;
  }
  .btn-ghost {
    border: 1px solid #e3ddd1;
    background: #fff;
    padding: 10px 16px;
    border-radius: 10px;
    cursor: pointer;
    font: inherit;
    font-size: 14px;
  }

  /* Pesan sukses (hijau) vs error (merah) */
  .pesan {
    margin: 14px 0 0;
    padding: 10px 12px;
    border-radius: 10px;
    font-size: 13px;
    background: #e7f6ec;
    color: #1e7a3f;
  }
  .pesan.is-error {
    background: #fdeaea;
    color: #b42318;
  }
  .galat {
    margin: 8px 0 0;
    padding: 10px 12px 10px 28px;
    background: #fff7f7;
    border: 1px solid #f6d4d4;
    border-radius: 10px;
    font-size: 13px;
    color: #b42318;
  }
  .galat li + li {
    margin-top: 4px;
  }

  /* Tabel */
  .panel-head {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .panel-head h2 {
    margin-bottom: 0;
  }
  .count {
    font-size: 12px;
    background: #f3efe7;
    padding: 3px 10px;
    border-radius: 999px;
    color: #6b625a;
  }
  .muted {
    color: #8a8178;
    font-size: 14px;
  }
  .table-wrap {
    overflow-x: auto;
    margin-top: 12px;
  }
  .tabel-menu {
    width: 100%;
    border-collapse: collapse;
    font-size: 14px;
  }
  .tabel-menu th {
    text-align: left;
    font-size: 11px;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: #8a8178;
    font-weight: 600;
    padding: 8px 10px;
    border-bottom: 1px solid #f0ebe1;
  }
  .tabel-menu td {
    padding: 10px;
    border-bottom: 1px solid #f5f1ea;
    vertical-align: middle;
  }
  .tabel-menu tr.editing {
    background: #fffaf0;
  }
  .right {
    text-align: right !important;
  }
  .item-name {
    font-weight: 600;
  }
  .item-cat {
    font-size: 12px;
    color: #8a8178;
  }
  .nowrap {
    white-space: nowrap;
  }
  .stok-tag {
    display: inline-block;
    min-width: 32px;
    text-align: center;
    padding: 2px 8px;
    border-radius: 999px;
    font-size: 12px;
    font-weight: 600;
    background: #e7f6ec;
    color: #1e7a3f;
  }
  .stok-tag.habis {
    background: #fdeaea;
    color: #b42318;
  }
  .aksi-kolom {
    text-align: right;
    white-space: nowrap;
  }
  .btn-sm {
    border: 1px solid #e3ddd1;
    background: #fff;
    padding: 5px 12px;
    border-radius: 8px;
    font: inherit;
    font-size: 12px;
    cursor: pointer;
    margin-left: 4px;
  }
  .btn-sm:hover {
    background: #faf8f3;
  }
  .btn-sm.danger {
    color: #b42318;
    border-color: #f6d4d4;
  }
  .btn-sm.danger:hover {
    background: #fdeaea;
  }
</style>