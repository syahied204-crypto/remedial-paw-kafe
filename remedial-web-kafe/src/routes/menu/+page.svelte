<script lang="ts">
  import MenuCard from "#lib/MenuCard.svelte";

  let { data } = $props();

  let kataKunci = $state("");
  let kategoriDipilih = $state("Semua");

  const menuTersaring = $derived(
      data.menu.filter((item) => {
      const cocokNama = item.nama
        .toLowerCase()
        .includes(kataKunci.trim().toLowerCase());
          const cocokKategori =
      kategoriDipilih === "Semua" || item.kategori === kategoriDipilih;
          return cocokNama && cocokKategori;
    })
  );
</script>

<div class="page-head">
  <div>
    <h1>Katalog Menu</h1>
    <p class="subtitle">Pilihan sajian kafe yang diperbarui langsung dari dapur.</p>
  </div>
  <span class="status-pill" class:online={data.dariApi} class:offline={!data.dariApi}>
    {data.dariApi ? "Terhubung ke API" : "Mode Offline (Data Cadangan)"}
  </span>
</div>

<div class="filter-bar">
  <input
    type="text"
    bind:value={kataKunci}
    placeholder="Cari nama menu..."
  />
  <select bind:value={kategoriDipilih}>
    <option value="Semua">Semua Kategori</option>
    <option value="Kopi">Kopi</option>
    <option value="Non-Kopi">Non-Kopi</option>
    <option value="Makanan">Makanan</option>
  </select>
</div>

<p class="meta">Menampilkan <strong>{menuTersaring.length}</strong> menu</p>

{#if menuTersaring.length === 0}
  <div class="empty-state">
    <p>Tidak ada menu yang cocok dengan pencarianmu.</p>
  </div>
{:else}
  <div class="grid-menu">
    {#each menuTersaring as menu (menu.id)}
      <MenuCard {menu} />
    {/each}
  </div>
{/if}

<style>
  .page-head {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 16px;
    margin-bottom: 20px;
    flex-wrap: wrap;
  }
  h1 {
    font-size: 30px;
  }
  .subtitle {
    margin: 6px 0 0;
    color: #8a8178;
    font-size: 14px;
  }
  .status-pill {
    font-size: 12px;
    font-weight: 600;
    padding: 5px 12px;
    border-radius: 999px;
    white-space: nowrap;
  }
  .status-pill.online {
    background: #e7f6ec;
    color: #1e7a3f;
  }
  .status-pill.offline {
    background: #fff4db;
    color: #9a6700;
  }
  .filter-bar {
    display: flex;
    gap: 12px;
    background: #fff;
    border: 1px solid #ece6da;
    border-radius: 14px;
    padding: 10px;
    margin-bottom: 12px;
  }
  .filter-bar input,
  .filter-bar select {
    padding: 10px 12px;
    border: 1px solid #e3ddd1;
    border-radius: 10px;
    font: inherit;
    font-size: 14px;
    background: #fff;
  }
  .filter-bar input {
    flex: 1;
  }
  .filter-bar select {
    min-width: 180px;
  }
  .meta {
    font-size: 13px;
    color: #8a8178;
    margin: 0 0 16px;
  }
  .grid-menu {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 16px;
  }
  .empty-state {
    text-align: center;
    padding: 48px 16px;
    background: #fff;
    border: 1px dashed #e3ddd1;
    border-radius: 14px;
    color: #8a8178;
  }
</style>