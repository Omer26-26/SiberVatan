# Linux ve güvenlik araçları

## Linux ve SSH

Dosya ararken tam yolun başındaki `/` ve gizli dosya adının başındaki `.` önemlidir. Dosyayı okuyamıyorsam önce `ls -l` ile izinleri ve `id` ile etkin kullanıcıyı kontrol ederim. Sahibi olduğum bir eğitim dosyasında izin değişikliği gerekiyorsa, değişikliği bilinçli yaparım.

SSH bağlantı şablonu:

```bash
ssh -p PORT KULLANICI@IZINLI_HEDEF
```

## Nmap

Nmap için öğrendiğim birkaç seçenek:

| Seçenek | Kullanım amacı |
| --- | --- |
| `-sn` | Ana makine keşfi |
| `-p` | Belirli portları seçme |
| `--top-ports N` | En yaygın N portu tarama |
| `-sV` | Servis sürümü tahmini |
| `-A` | Birden fazla gelişmiş tespit seçeneğini etkinleştirme |

`-F` ve `--top-ports N` aynı seçenek değildir: ilki Nmap'in hızlı port kümesini, ikincisi belirtilen sayıdaki yaygın portu seçer. Çıktılarda açık port ile servis sürümünü ayrı aşamalarda doğrularım.

## Diğer araçlar

- `tcpdump`: Ağ kaydı alma ve mevcut kaydı okuma.
- Metasploit: Modülleri, payload kavramını ve oturum yönetimini öğrenme.
- Shodan ve theHarvester: Herkese açık kaynaklardan varlık keşfi yapma. Arama sonucunun doğruluğunu ayrıca kontrol etme.
- CyberChef: Kodlama ve veri dönüştürme işlemlerini görsel olarak deneme.
- Volatility 3: Bellek analizi araçlarına giriş.

Bu notlardaki komutlar eğitim amaçlıdır; hedef sistem üzerinde çalışma yetkisi gerekir.
