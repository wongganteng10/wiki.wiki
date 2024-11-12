# perintah terminal agar lebih cepat dan jangan lupa sesuaikan ip nya  dengan ip lokal mikrotik nya 

```
/ip firewall address-list
add address=10.10.10.0/24 comment="=== IP LOKAL ===" list=IP-LOKAL

/ip firewall raw
add action=add-dst-to-address-list address-list=IP-GAME address-list-timeout=\
    none-dynamic chain=prerouting comment="=== MOBILE LEGEND ===" \
    dst-address-list=!IP-LOKAL dst-port=\
    5000-5221,5224-5227,5229-5241,5243-5508,5551-5559,5601-5700,9001,9443 \
    protocol=tcp src-address-list=IP-LOKAL
add action=add-dst-to-address-list address-list=IP-GAME address-list-timeout=\
    none-dynamic chain=prerouting comment="=== MOBILE LEGEND ===" \
    dst-address-list=!IP-LOKAL dst-port=5520-5529,10003,30000-30300 protocol=\
    tcp src-address-list=IP-LOKAL
add action=add-dst-to-address-list address-list=IP-GAME address-list-timeout=\
    none-dynamic chain=prerouting comment="=== MOBILE LEGEND ===" \
    dst-address-list=IP-LOKAL dst-port=\
    4001-4009,5000-5221,5224-5241,5243-5508,5551-5559,5601-5700 protocol=udp \
    src-address-list=IP-LOKAL
add action=add-dst-to-address-list address-list=IP-GAME address-list-timeout=\
    none-dynamic chain=prerouting comment="=== MOBILE LEGEND ===" \
    dst-address-list=IP-LOKAL dst-port=\
    2702,3702,5517,5520-5529,8001,9000-9010,9992,10003,30000-30300 protocol=udp \
    src-address-list=IP-LOKAL

/ip firewall mangle
add action=mark-connection chain=prerouting comment="=== MOBILE LEGEND ===" \
    dst-address-list=IP-GAME new-connection-mark=KONEKSI-GAME passthrough=yes \
    src-address-list=IP-LOKAL
add action=mark-packet chain=forward comment="=== MOBILE LEGEND ===" \
    connection-mark=KONEKSI-GAME new-packet-mark=PAKET-GAME passthrough=no

/queue simple
add max-limit=3M/3M name=TRAFIK-GAME packet-marks=PAKET-GAME priority=1/1 queue=\
    pcq-upload-default/pcq-download-default target=10.10.10.0/24


```