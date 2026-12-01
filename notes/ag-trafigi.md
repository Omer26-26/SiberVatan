# Ağ trafiği inceleme akışı

Wireshark veya TShark ile bir paket kaydını incelerken kullandığım genel sıra:

1. Dosyanın kaynağını ve bütünlüğünü kontrol ederim. Eğitim materyali bir hash veriyorsa indirilen dosyanın hash değeriyle karşılaştırırım.
2. Önce protokol dağılımına, uç noktalara ve dikkat çeken portlara bakarım.
3. Soruyla ilgili protokole göre görüntü filtresi uygularım. Örnekler: `http`, `tcp.port == 23`, `smtp`.
4. İlgili paketi seçip **Follow → TCP Stream** ile istemci ve sunucu arasındaki konuşmayı okurum.
5. Dosya aktarımı varsa Wireshark içindeki **File → Export Objects** seçeneğiyle nesneyi çıkarırım. Çıkarılan dosyayı açmadan önce türünü ve güvenliğini kontrol ederim.
6. Sonucu tek bir pakete dayanarak yazmam; istek, yanıt ve ilgili akışın birbiriyle tutarlı olmasına bakarım.

Komut satırında örnek inceleme:

```bash
tshark -r ORNEK_KAYIT.pcap -q -z io,phs
tshark -r ORNEK_KAYIT.pcap -Y "http" -T fields -e frame.number -e ip.src -e ip.dst -e _ws.col.Info
```

Paket kayıtları hesap bilgileri, konuşmalar veya başka özel veriler içerebilir. Bu nedenle çalışma kayıtlarını depoya eklemiyorum.
