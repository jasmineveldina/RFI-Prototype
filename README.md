# Prototype Platform RFI – Sistem AML CFT CPF (Fase 2)

Prototype klik-able untuk platform RFI (Request for Information dari bank koresponden) sebagai menu di Sistem AML CFT CPF.

> Prototype desain dengan **data fiktif**. Bukan sistem resmi dan tidak terhubung ke data nasabah mana pun.

## Cara mencoba alur
Ganti role lewat menu nama di kanan atas:

| Role | Yang bisa dicoba |
|---|---|
| Maker KP | Upload RFI (single/bulk), Report RFI, Dashboard, review jawaban UKO |
| Checker KP / Signer KP | Approval RFI; approval Signer membuat RFI ID & Nota DIO otomatis |
| Maker UKO | Pemenuhan RFI: isi jawaban, Nomor Surat, lampiran, Save Draft / Submit |
| Checker UKO / Signer UKO | Approval jawaban UKO sebelum dikirim ke AML KP |

## Publikasi lewat GitHub Pages
1. Upload seluruh isi folder ini (index.html, folder `assets/`, README.md) ke root repository.
2. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
3. Setelah 1–2 menit, situs tersedia di `https://<username>.github.io/<nama-repo>/`.

Halaman diberi tag `noindex` supaya tidak muncul di mesin pencari, tetapi tetap bisa dibuka oleh siapa pun yang punya link.
