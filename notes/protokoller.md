# Protokol analizi notları

## HTTP

HTTP istek ve yanıtlarını birlikte okuyarak indirilen nesnenin hangi işlemle geldiğini belirlerim. Bir form gönderimi incelenirken yalnızca istek gövdesine değil, sunucunun yanıtına da bakmak gerekir; gönderilen değer başarılı bir oturum açma anlamına gelmeyebilir.

## FTP ve Telnet

Şifreleme kullanılmayan örnek trafiklerde kullanıcı adı ve parola açık metin görünebilir. FTP kontrol kanalında `USER`, `PASS` ve sunucu yanıtları; Telnet için ise TCP akışı önemlidir. Bunları yalnızca izinli eğitim kayıtlarında incelerim.

## SMTP

SMTP paketlerinden e-posta başlıkları ve iletinin gövdesi okunabilir. Aktarımın türüne göre kodlanmış içeriği ayrıca çözmek gerekebilir. Bulunan gerçek kişisel verileri veya kimlik bilgilerini herkese açık notlara koymam.

## VoIP ve RTP

Önce VoIP çağrısını ve ilgili RTP akışlarını belirlerim. Wireshark içindeki **Telephony → VoIP Calls** ve RTP oynatıcı, görüşmeyi analiz etmeye yardımcı olabilir. Çıkarılmış ses dosyalarını yayımlamam.

## Temel ders

Bir pakette görülen veri ile ondan çıkarılan sonuç ayrı şeylerdir. Özellikle giriş denemeleri ve dosya indirmelerinde sonucu sunucu yanıtı veya sonraki paketlerle doğrulamak gerekir.
