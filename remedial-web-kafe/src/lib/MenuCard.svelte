<script lang="ts">
  import type { Menu } from "#lib/api.ts";

  let { menu }: { menu: Menu } = $props();
  const tersedia = $derived(menu.stok > 0);
</script>

<article class="kartu-menu" class:tersedia class:habis={!tersedia}>
  <div class="atas">
    <span class="kategori">{menu.kategori}</span>
    <span class="badge">
      <span class="indikator"></span>
      {tersedia ? `Stok ${menu.stok}` : "Habis"}
    </span>
  </div>
  <h3>{menu.nama}</h3>
  <div class="bawah">
    <p class="harga">Rp {menu.harga.toLocaleString("id-ID")}</p>
    <span class="ket">{tersedia ? "Tersedia" : "Kosong"}</span>
  </div>
</article>

<style>
  .kartu-menu {
    background: #fff;
    border: 1px solid #ece6da;
    border-radius: 14px;
    padding: 16px 18px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    transition: transform 0.15s, box-shadow 0.15s;
  }
  .kartu-menu:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 18px rgba(31, 26, 23, 0.06);
  }
  .atas {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .kategori {
    font-size: 11px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #8a8178;
  }
  .badge {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-size: 12px;
    padding: 3px 10px;
    border-radius: 999px;
  }
  .indikator {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: currentColor;
  }
  h3 {
    font-size: 17px;
  }
  .bawah {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-top: 1px solid #f0ebe1;
    padding-top: 10px;
  }
  .harga {
    margin: 0;
    font-weight: 700;
  }
  .ket {
    font-size: 12px;
    color: #8a8178;
  }

  /* === Class kondisional: inti Skenario Uji 5 === */
  .tersedia .badge {
    background: #e7f6ec;
    color: #1e7a3f;
  }
  .habis .badge {
    background: #fdeaea;
    color: #b42318;
  }
  .habis {
    background: #faf8f5;
  }
  .habis h3,
  .habis .harga {
    color: #9b928a;
  }
</style>