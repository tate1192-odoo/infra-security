# fail2ban

## Etkin yapılandırma (`/etc/fail2ban/jail.local`)

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 4
ignoreip = 127.0.0.1/8 ::1 <yönetici-IP>

[sshd]
enabled  = true
port     = 22
backend  = auto
maxretry = 3
bantime  = 2h

[recidive]
enabled  = true
bantime  = 1w
findtime = 1d
maxretry = 3
```

`ignoreip` KRİTİK: yöneticinin çıkış IP'si burada değilse, üç yanlış denemeden sonra
sunucudan kilitlenirsin. IP değişiyorsa (mobil/CGNAT) alternatif: `/etc/fail2ban/jail.d/`
içinde `ignoreip`'e hostname yazmak çalışmaz — IP gerekir; o zaman SSH'ta
`Match Address` ile ayrı bir port/anahtar ya da `bantime.increment` ile kısa ban tercih edilir.

## Durum kontrolü

```bash
fail2ban-client status            # jail listesi
fail2ban-client status sshd       # failed / banned / total
fail2ban-client status recidive
fail2ban-client banned            # tüm ban'lar
```

Mevcut sunucuda `sshd` jail'i normal çalışıyor (toplam ~29 failed, birkaç ban).
`recidive` journal'ı `fail2ban.service`'i izliyor — fail2ban kendi yeniden başlatmalarını
ban'lamasın diye `ignoreip` kapsamı kontrol edilir.

## Tuzaklar

- `recidive` için `backend = auto` sorun çıkarabilir: journal tabanlı jail'de
  `_SYSTEMD_UNIT=fail2ban.service` filtresi beklenmeyen eşleşmeler üretir. Ban sayısı
  0 kalıyorsa `fail2ban-client -d | grep recidive` ile filtre eşleşmesini oku.
- Saat dilimi: `findtime`/`bantime` sunucu saatine göre. `timedatectl` UTC ise log
  satırlarıyla karşılaştırırken karışır — UTC'de bırakmak tercih edilir.
- Ban listesini temizlemek: `fail2ban-client set sshd unbanip <ip>`. Kendini ban'ladıysan
  konsoldan (VNC/sağlayıcı paneli) gir, SSH'tan giremezsin.
- Kural değiştirdikten sonra `fail2ban-client reload`, sonra `status <jail>` ile
  **yeni** değerleri oku; config dosyasını okumak yetmez.
