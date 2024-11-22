# Selamat datang wiki PPL-IF5A-Trunojoyo2024-02!

Kali ini masalahnya alat kolaborasi. Kok tau? Bagaimanapun juga, tidak memahami apa git.

## Langkah demi langkah dari klon

### Klon
Sebagai awal dari perintah, gunakan cmd, powershell, bash, atau sejenisnya. Pastikan lokasi yang dituju. Contoh perintah yang digunakan.
Untuk lebih cepat, bisa seperti ini:
```cmd
C:\Users\YouUserName\Downloads> git clone https://github.com https://github.com/AbyanMNA/PPL-IF5A-Trunojoyo2024-02.git
```
Jika ingin klon tapi pakai nama folder selain nama folder yang disediakan otomatis oleh git:
```bash
kachina@uthabitikachina: ~$ git clone https://github.com https://github.com/AbyanMNA/PPL-IF5A-Trunojoyo2024-02.git test.kachina.svr
```
Jika ingin klon dengan branch lain:
```ps1
PS C:\Users\Everest\Downloads> git clone https://github.com https://github.com/AbyanMNA/PPL-IF5A-Trunojoyo2024-02.git --branch UthabitiKachina_SPRINT3N4
```

### Buat cabang (branch) baru
Anda dapat membuat cabang baru dengan cara seperti ini: (misal dari branch `Trunojoyo-UthabitiKachina` sebagai bawahan pengganti `main`)
```sh
$ git branch your-Branch_Name Trunojoyo-UthabitiKachina
$ git switch your-Branch_Name
```
atau
```sh
$ git switch -f -c your-Branch_Name
```

### Commit dan PUSH
Setelah selesai edit, hapus, maupun tambah, pastikan cermat branch yang dipilih. Jika keliru, bisa kembali ke langkah sebelumnya.
Sebelum melakukan commit, simpan dan tutup semua aplikasi yang berdampak pada folder yang sudah di-klon.
Untuk melakukan commit, disertakan perintah `git add` jika ingin menambahkan berkas:
```sh
$ git add *
$ git commit -am "Isikan anda lakukan untuk commit"
```sh
Setelah commit, sebaiknya jangan edit, ubah, tambah, maupun hapus berkas/folder. Lebih baik langsung PUSH
```sh
$ git push
$ output omitted
```sh

### OK
Selesai untuk belajar dari awal melalui klon. Anda dapat melakukan sendiri sembari bantuan lewat perintah `git --help` lebih lanjut. Atau cari internet atau komunikasi dengan AI.