Oke! Saya buatkan **README.md** lengkap untuk catatan Anda tentang **switch printer USB antar VM di Proxmox**. Saya sertakan semua langkah, script, dan tips supaya bisa langsung dicatat dan dijadikan referensi.

---

````markdown
# USB Printer Switch untuk VM di Proxmox

Dokumentasi ini mencatat cara membuat sistem **USB printer switch** untuk printer **Epson LX-310** agar bisa dipindahkan antar VM tanpa mematikan VM.

---

## 1. Informasi Sistem

- Host: Proxmox VE
- Printer: Epson LX-310 (USBID: `04b8:0046`)
- VM yang digunakan: VM103 dan VM105
- Tujuan: Printer hanya aktif di satu VM, dapat pindah antar VM tanpa restart

---

## 2. Cek Printer di Host Proxmox

Jalankan perintah:

```bash
lsusb
````

Output contoh:

```
Bus 001 Device 004: ID 04b8:0046 Seiko Epson Corp. LX-310
```

Catat **vendorID:productID**:

```text
USBID="04b8:0046"
```

---

## 3. Test Manual Memasang USB ke VM

### Pasang ke VM103

```bash
qm set 103 -usb0 host=04b8:0046
qm config 103  # cek usb0 muncul
```

### Pindahkan ke VM105

```bash
qm set 103 -delete usb0
qm set 105 -usb0 host=04b8:0046
```

> Pastikan di **Hardware tab VM** muncul/hilang sesuai perubahan.

---

## 4. Script Switch Printer Otomatis

Buat file script:

```bash
nano /root/switch-printer.sh
```

Isi:

```bash
#!/bin/bash

VM1=103
VM2=105
USBID="04b8:0046"

# Cek printer ada di VM1 atau tidak
if qm config $VM1 | grep $USBID; then
    qm set $VM1 -delete usb0
    qm set $VM2 -usb0 host=$USBID
    echo "Printer switched to VM105"
else
    qm set $VM2 -delete usb0
    qm set $VM1 -usb0 host=$USBID
    echo "Printer switched to VM103"
fi
```

Buat executable:

```bash
chmod +x /root/switch-printer.sh
```

Tes manual:

```bash
/root/switch-printer.sh
```

Printer akan pindah antar VM tanpa restart VM.

---

## 5. Tips Stabilitas USB

* Kadang lebih stabil pakai USB3:

```bash
qm set 103 -usb0 host=04b8:0046,usb3=yes
qm set 105 -usb0 host=04b8:0046,usb3=yes
```

* Pastikan printer **tidak sedang dipakai VM lain**.
* Jika printer tidak muncul di VM Windows, periksa **Device Manager → Ports / Printers**.
* Bisa lakukan **Refresh Hardware tab** di Proxmox UI setelah switch.

---

## 6. Web Interface Sederhana (Opsional)

Bisa dibuat supaya **switch printer dari HP / browser**:

### Contoh File `printer.php` (dengan Apache + PHP)

```php
<?php
if(isset($_GET['switch'])){
    $output = shell_exec("sudo /root/switch-printer.sh");
}
?>
<!DOCTYPE html>
<html>
<head>
<title>Printer Switch</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body{font-family: Arial; text-align:center; margin-top:50px;}
button{font-size:20px; padding:20px; width:200px;}
</style>
</head>
<body>
<h2>Printer Controller</h2>
<form>
<button name="switch" value="1">Switch Printer</button>
</form>
<?php if(isset($output)) echo "<p>$output</p>"; ?>
</body>
</html>
```

### Konfigurasi sudoers untuk PHP

```bash
visudo
```

Tambahkan baris:

```
www-data ALL=(ALL) NOPASSWD: /root/switch-printer.sh
```

Buka di browser HP:

```
http://IP-PROXMOX/printer.php
```

Klik tombol → printer pindah antar VM tanpa login Proxmox.

---

## 7. Kesimpulan

* Printer USB bisa dipindah antar VM **tanpa mematikan VM**.
* Script sederhana `/root/switch-printer.sh` cukup untuk switch otomatis.
* Bisa ditambah **web interface** untuk kontrol dari HP.
* Gunakan `lsusb` untuk menemukan USBID printer.
* Tambahkan `usb3=yes` untuk stabilitas di beberapa printer.

---

## 8. Referensi

* [Proxmox USB Passthrough](https://pve.proxmox.com/wiki/USB_passthrough)
* `lsusb` command di Linux
* Windows Device Manager untuk cek printer

---

```

---

Kalau mau, saya bisa buatkan **versi README.md dengan Web Panel HP modern** yang **langsung menampilkan VM mana yang sedang pegang printer** + tombol switch cepat, siap dipakai.  

Apakah mau saya buatkan versi itu juga?
```
