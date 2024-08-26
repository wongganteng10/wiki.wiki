Sumber: http://docs.kali.org/installation/kali-linux-live-usb-install


==burn menggunakan dd==

Delete semua partisi di flashdisk dengan (asumsi flashdisk = /dev/sdb)

 fdisk /dev/sdb
 d
 d
 d
 d
 w


Perintahnya kira-kira

 dd if=kali-linux-2017.2-amd64.iso of=/dev/sdb bs=512k
 dd if=kali-linux-2018.1-amd64.iso of=/dev/sdc bs=512k
 dd if=kali-linux-2020.2-installer-amd64.iso of=/dev/sdc bs=512k
 dd if=kali-linux-2020.3-installer-amd64.iso of=/dev/sdc bs=512k


Kadang harus di perbaiki menggunakan parted

 parted /dev/sdX
 print
 mklabel gpt

==burn menggunakan unetbootin==

Teknik ini lebih cespleng ..

* Install unetbootin

 apt-get install unetbootin

* buat file system FAT32

 fdisk /dev/sdb <- buat partisi /dev/sdb1
 mkfs.vfat -n KALILINUX /dev/sdb1

* cabut & masukan USB 
* jalankan unetbootin & burn iso kali linux
* siapkan firmware driver wifi kalau di perlukan, untuk laptop axioo ternyata iwlwifi-5000-*.ucode harus di copy ke USB

Booting

Waktu instalasi pilih graphical install.

==Buat Partisi Presistance==

Cabut USB, kemudian masukan kembali agar partisi yang dibuat oleh dd dapat di deteksi.

Sisa USB yang tidak digunakan bisa di partisi menjadi partisi presistance menggunakan

 gparted /dev/sdb
 fdisk /dev/sdb

Kemudian di format ext4 menggunakan perintah

 mkfs /dev/sdb2

Selesai di format, lakukan 

 mkdir /mnt/usb
 mount /dev/sdb2 /mnt/usb
 echo "/ union" >> /mnt/usb/persistence.conf
 umount /mnt/usb

==Referensi==

* http://docs.kali.org/installation/kali-linux-live-usb-install

==Pranala Menarik==

* [[Kali Linux]]
* [[Kali Linux: Membuat LiveUSB]]
* [[Kali Linux: Instalasi dari LiveUSB]]
* [[Kali Linux: Mengaktifkan Metasploit]]
* [[Kali Linux: Recompile Kernel]]
