# Parola Elde Etme ve Kırma Teknikleri

**Sızma testleri için kanıta dayalı, ileri seviye ve uygulamalı el kitabı.**

![Sürüm](https://img.shields.io/badge/s%C3%BCr%C3%BCm-1.3-0b5?style=flat-square)
![Sayfa](https://img.shields.io/badge/sayfa-389-0b5?style=flat-square)
![Bölüm](https://img.shields.io/badge/b%C3%B6l%C3%BCm-60-0b5?style=flat-square)
![Dil](https://img.shields.io/badge/dil-T%C3%BCrk%C3%A7e-555?style=flat-square)
![Biçim](https://img.shields.io/badge/bi%C3%A7im-A4%20·%20PDF%20·%20aranabilir-555?style=flat-square)
![Lisans](https://img.shields.io/badge/lisans-AGPL--3.0--only-1a5?style=flat-square)

Hazırlayan: **Cuma KURT** · cumakurt@gmail.com · [linkedin.com/in/cuma-kurt-34414917](https://www.linkedin.com/in/cuma-kurt-34414917/)

Depo: [github.com/cumakurt/parola_kirma_teknikleri](https://github.com/cumakurt/parola_kirma_teknikleri)

---

## İndir

Kitabın PDF'i bu deponun kökünde yer alır: [`parola_kirma_teknikleri.pdf`](parola_kirma_teknikleri.pdf)

| Yöntem | Adres |
|---|---|
| Doğrudan indirme | <https://github.com/cumakurt/parola_kirma_teknikleri/raw/HEAD/parola_kirma_teknikleri.pdf> |
| Depo sayfası | <https://github.com/cumakurt/parola_kirma_teknikleri> |
| Git ile | `git clone https://github.com/cumakurt/parola_kirma_teknikleri.git` |

| Dosya | Açıklama | Boyut |
|---|---|---|
| `parola_kirma_teknikleri.pdf` | Kitabın tamamı — 389 sayfa, A4, yer imli, aranabilir metin katmanlı | 8,4 MB |

Doğrulama (bütünlük kontrolü):

```text
SHA-256  52da938d9b78471c131df972262507eaad52bae06731031ff573b637be92553f
Sayfa    389 · A4 (595 × 842 pt) · 8.731.445 bayt
Yer imi  830 giriş (kısım → bölüm → alt başlık)
```

> Dosyayı indirdikten sonra `sha256sum parola_kirma_teknikleri.pdf` ile özeti karşılaştırabilirsiniz.

---

## Bu kitap neyi anlatıyor?

Çoğu kaynak ya tek bir aracın kullanım kılavuzudur ya da doğrulanmamış hız tablolarından ibarettir. Bu kitap, kimlik bilgisinin **yaşam döngüsünü** bir bütün olarak ele alır:

> **elde etme → doğrulama → dönüştürme → kırma → kullanma → savunma**

Metnin omurgası üç sorudur:

1. **Nerede?** Kimlik bilgisi hangi katmanda durur — insan, ağ, işletim sistemi, uygulama, bulut, fiziksel ortam?
2. **Hangi biçimde?** Düz metin, özet (hash), şifreli blob, oturum bileti, challenge-response malzemesi veya kurtarma anahtarı mı?
3. **Hangi maliyetle?** Çevrimiçi deneme mi, çevrimdışı kırma mı; kaç aday, hangi KDF, hangi donanım, ne kadar süre ve hangi hukuki sınır?

Bu yüzden kitabın yarısından fazlası **artefakt çıkarma ve aday üretimine** ayrılmıştır; hashcat veya John the Ripper yalnızca son aşamadır.

---

## İçerik: 9 kısım, 60 bölüm, 8 ek

<details open>
<summary><strong>I. Temeller ve Saldırı Yüzeyi</strong> (1–5)</summary>

1. Kimlik Bilgisi, Parola ve Saldırı Yüzeyi
2. Kimlik Doğrulama ve Parola Saklama Modelleri
3. Hash, KDF ve Şifreleme: Kavramsal Ayrımlar
4. Aday Uzayı, Entropi ve Kırma Maliyeti
5. İnsan Faktörü ve Hedefe Özgü Aday Üretimi

</details>

<details>
<summary><strong>II. Kimlik Bilgisini Elde Etme</strong> (6–13)</summary>

6. OSINT, Sızıntı Verisi ve Kurumsal Profil
7. Ağdan Kimlik Bilgisi Yakalama
8. Active Directory ve Kerberos: Roasting, Spraying, DCSync
9. Uç Noktadan Kimlik Bilgisi Çıkarma
10. Tarayıcılar ve Parola Yöneticileri
11. Fiziksel Erişim, Donanım ve Yan Kanallar
12. Sosyal Mühendislik, Kimlik Avı ve MFA Atlatma
13. Web, API ve Bulut Uygulamalarından Kimlik Bilgisi

</details>

<details>
<summary><strong>III. Kırma: Araçlar, Strateji ve Algoritmalar</strong> (14–19)</summary>

14. Hashcat: Mimari, Saldırı Modları ve Operasyon
15. John the Ripper: Jumbo Sürümü ve Format Ekosistemi
16. Wordlist Mühendisliği ve Kural (Rule) Motorları
17. İleri Aday Üretimi: PRINCE, PCFG, Markov ve Dağıtık Kırma
18. Algoritmaya Özgü Kırma Stratejileri
19. Arşivler, Diskler ve Şifreli Kaplar

</details>

<details>
<summary><strong>IV. Kablosuz Güvenliği: Derinlemesine</strong> (20–27)</summary>

20. 802.11 Temelleri, Radyo ve Keşif
21. Wi-Fi Yakalama, Dönüştürme ve Analiz Araçları
22. WEP, WPS ve Legacy Saldırılar
23. WPA/WPA2-Personal: 4-Way Handshake, PMKID ve Kırma
24. WPA3, SAE, Dragonblood ve Wi-Fi 7
25. Kurumsal Wi-Fi: 802.1X, EAP ve Rogue AP
26. Wi-Fi'da Ortadaki Adam ve İstemci Saldırıları
27. Wi-Fi Operasyonel İş Akışı ve Araç Zinciri

</details>

<details>
<summary><strong>V. Ortadaki Adam ve Modern Kimlik</strong> (28–32)</summary>

28. Ortadaki Adam: ARP, DNS, DHCPv6 ve İsim Çözümleme
29. SMB, LDAP, HTTP Relay ve Kimlik Bilgisi Zorlama
30. AD CS, Kerberos ve Sertifika Tabanlı Yükseltme
31. Modern Kimlik: Passkey, OAuth, Token ve Infostealer
32. AI/LLM Destekli Aday Üretimi ve Güncel Araştırma

</details>

<details>
<summary><strong>VI. MFA, Şifre Kırma, Hedefli Wordlist ve Kuantum Sonrası</strong> (33–37)</summary>

33. MFA Atlatma: Yöntemler, Koşullar ve Savunma
34. Şifre mi, Parola mı? Terminoloji ve Şifre Kırma
35. Kişiye ve Kuruma Özel Wordlist Mühendisliği
36. Kuantum Sonrası Kriptografi, Zafiyetler ve Kırma Yöntemleri
37. Uçtan Uca Atölye: MitM → Hash Yakalama → Kırma

</details>

<details>
<summary><strong>VII. Savunma, Ölçek ve Raporlama</strong> (38–40)</summary>

38. Donanım, GPU Ekonomisi ve Dağıtık Kırma
39. Savunma, Tespit ve Kimlik Güvenliği
40. Kanıt, Raporlama ve Hukuki Çerçeve

</details>

<details>
<summary><strong>VIII. Uzak Erişim, Bulut ve Kurumsal Platformlar</strong> (41–46)</summary>

41. RDP, VNC ve Uzak Erişim Kimlik Bilgileri
42. VPN: OpenVPN, WireGuard, IPsec/IKEv2 ve TunnelCrack
43. Exchange, OWA ve E-posta Kimlik Bilgileri
44. Mobil (iOS/Android) ve MDM Kimlik Bilgileri
45. Konteyner, Kubernetes ve Bulut Kimlik Playbook'u
46. Kurumsal Legacy Platformlar ve Yedek Sistemleri

</details>

<details>
<summary><strong>IX. Değerlendirme Ölçütleri, Tespit ve İşletim</strong> (47–60)</summary>

47. Kanonik Okuma Haritası
48. Hibrit Kimlik: AD, Entra Connect ve Federasyon
49. AD CS ve Kerberos: Kontrol Kataloğu
50. Ağ Cihazı, RADIUS ve Yönetim Kartı
51. Ayrıcalıklı Erişim Kasaları ve Yapılandırma Sırları
52. SaaS Oturumu ve RDP Dışındaki Uzak Erişim
53. Türkçe Parola: Doğrulama, Normalizasyon ve Politika
54. Karar Defteri: Ne Zaman Durulur, Ne İddia Edilir?
55. Bellek, Uyku Dosyası ve Çevrimdışı İz
56. Veritabanı, Yedek ve Hipervizör Kimliği
57. Tespit Mühendisliği
58. Angajman, KVKK ve Kanıtın İşletimi
59. Laboratuvar Mimarisi
60. Akıllı Kart, Hello, Passkey ve Hesap Kurtarma

</details>

<details>
<summary><strong>Ekler A–H</strong></summary>

| Ek | İçerik |
|---|---|
| **A** | Hashcat ve John Mod Matrisi — doğrulanmış mod numaraları ve format adları |
| **B** | Sentetik Laboratuvar ve Yeniden Üretim — ortam, sentetik hash'ler, benchmark, uygulama görüntüleri dizini |
| **C** | Sözlük ve Operasyonel Kontrol Listesi — 40 maddelik teknik sözlük, angajman/kırma/rapor öncesi listeler |
| **D** | Uçtan Uca Sentetik Senaryolar — Kerberoasting, web hash sızıntısı, ele geçirilen dizüstü |
| **E** | Teknik Taksonomisi — A–K gruplarında 100'ü aşkın satırda teknik/artefakt/ön koşul/savunma |
| **F** | Kapsamlı Araç Kataloğu — işlev, tipik kullanım ve resmî kaynak |
| **G** | Wi-Fi Saha Föyleri ve Laboratuvar Şablonları — topoloji, senaryo föyleri, komut kartı, kanıt föyü |
| **H** | Tamamlayıcı Saldırı Yöntemleri — SSH ajanı, SAML/SSO imza, MFP/LDAP, VoIP, linked server, CI/CD, BLE/NFC, honeytoken |

Ayrıca **276 doğrulanmış kaynak** içeren bir kaynakça; yalnızca metinde fiilen atıf verilen künyeler listelenir.

</details>

---

## Kanıt standardı ve yeniden üretilebilirlik

Kitap, her iddiayı dört kanıt sınıfından birine yerleştirir: **normatif** (RFC/NIST/OWASP/üretici belgesi), **ölçüm** (yazarın laboratuvarında çalıştırılan komutun çıktısı, donanım ve sürümle birlikte), **gözlem** (kaynağı belirtilmiş yayımlanmış davranış) ve **sentetik örnek** (tanımlı varsayımı gösteren örnek).

| Öğe | Sayı | Not |
|---|---|---|
| Şema ve diyagram | **34** | Graphviz + Matplotlib ile deterministik üretim |
| Gerçek terminal çıktısı | **9** | İzole laboratuvarda gerçekten çalıştırılan komutlardan; ham çıktılar saklanır |
| Uygulama görüntüsü | **60** | Her bölümde bir tane; sentetik verilerle yeniden oluşturulmuş örnek oturum |
| Kaynak | **276** | Metindeki her anahtar kaynakçada bir künyeye bağlanır |
| PDF yer imi | **830** | Kısım → bölüm → alt başlık; içindekiler tıklanabilir |

**Terminal** ve **Uygulama** görüntüleri ayrı ayrı etiketlenir. Uygulama görüntüleri bir angajmandan alınmış ekran görüntüsü değildir; araç adını, komut akışını ve beklenen çıktı biçimini öğretmek için üretilmiştir. Hız rakamları donanıma, sürücüye ve parametrelere göre büyük ölçüde değiştiği için kitapta mutlak "kırılma süresi" iddiası yerine kendi ortamınızda `hashcat -b` çalıştırmanız önerilir.

Araç sürümleri: aircrack-ng 1.7, hcxdumptool/hcxpcapngtool 7.1.2, reaver 1.6.6, wifite2 3.0.0, bettercap 2.41.5, hashcat 8.0.0, John the Ripper 1.9.0-jumbo.

---

## Kimler için, hangi ön koşulla?

**Hedef kitle:** sızma testi yapan güvenlik mühendisleri, olay müdahale ekipleri, kırmızı takım operatörleri, kimlik ve erişim yönetimi mimarları, uygulama güvenliği uzmanları, ileri seviye CTF katılımcıları.

**Ön koşul:** temel Linux, ağ ve kriptografi bilgisi. Komutlar aksi belirtilmedikçe Kali Linux üzerinde hashcat 8.0.0 ve John the Ripper 1.9.0-jumbo ile sınanmıştır.

**Laboratuvar:** 4 çekirdekli/16 GB RAM Linux VM, ikinci bir Windows 11/Server 2022 VM (isteğe bağlı AD), izole Wi-Fi laboratuvarı ve monitor mode destekli adaptör (ayrı SSID), kendi ürettiğiniz örnek arşiv/belge/kasa dosyaları, GPU yoksa PoCL/OpenCL.

---

## Nereden başlamalı?

| Amacınız | Okuyun |
|---|---|
| Kavramları ve maliyet hesabını oturtmak | 1 → 2 → 3 → 4 |
| Hemen hashcat/John kullanmak | 14 → 15 → 16 (gerekirse 2 ve 4'e dönün) |
| Active Directory değerlendirmesi | 8 → 30 → 49 → 57 |
| Wi-Fi saha çalışması | 20 → 21 → 23/24/25 → 27 ve Ek G |
| Kurumsal artefakt envanteri | 9 → 41–46 → 50–52 |
| MFA ve modern kimlik | 31 → 33 → 60 |
| Savunma ve raporlama | 39 → 40 → 54 → 57 → 58 |
| Hangi bölüm asıl kaynak? | **47. Kanonik Okuma Haritası** |

**Okuma notu:** 47. bölüm, aynı konunun birden fazla yerde geçtiği durumlarda hangi bölümün asıl kaynak olduğunu söyler; 47–60 arası bölümler yeni komut kataloğu değil, **ön koşul / etki / tespit / savunma** katmanıdır.

---

## Depo hakkında

Bu depo, kitabın yayımlanmış PDF sürümünü ve bu tanıtım dosyasını barındırır. Kitap tek dosya hâlinde dağıtılır; okumak için ek kurulum gerekmez, yalnızca bir PDF görüntüleyici yeterlidir.

- **Sürüm:** 1.3 (Aralık 2026)
- **Lisans:** AGPL-3.0-only — ayrıntı için [Lisans](#lisans) bölümü
- **Son güncelleme:** kitap metni ve kaynakça aynı sürümde dondurulmuştur
- **Katkı:** GitHub *Issues* üzerinden hata, eksik veya güncelliğini yitirmiş bölüm bildirimi yapılabilir; lütfen bölüm numarasını ve sayfayı yazın

Düzeltmeler yeni bir sürüm numarasıyla yayımlanır; eski sürümler depo geçmişinde kalır.

---

## Yasal uyarı

Bu kitap bir saldırı kılavuzu değil, **yetkili güvenlik değerlendirmeleri** için bir mühendislik referansıdır. Anlatılan her teknik yalnızca yazılı yetkilendirme (rules of engagement), açık kapsam ve hukuka uygun test ortamı bulunduğunda kullanılabilir. Bir sistemde parola denemek, kimlik bilgisi toplamak, trafik yakalamak veya şifreli bir artefaktı çözmeye çalışmak, sahibinin izni olmadan çoğu hukuk düzeninde suçtur.

Türkiye'de 5237 sayılı TCK m.243–245/A; ABD'de CFAA; Birleşik Krallık'ta Computer Misuse Act ve Avrupa Konseyi Siber Suç Sözleşmesi sınırları çizer. Kişisel veri işlenen testlerde GDPR m.32 ve KVKK ayrıca devreye girer.

Kitaptaki **tüm parolalar, hash'ler, kullanıcı adları, SSID'ler ve terminal çıktıları sentetiktir**; gerçek bir kişiye veya kuruma ait kimlik bilgisi kullanılmamıştır.

> Üretim sistemlerinde açık yazılı izin olmadan parola denemeyin. Kilitlenme, hesap kilidi, hizmet kesintisi veya veri bozulmasına yol açabilecek testleri önceden yazılı olarak sınırlandırın. Ele geçirilen gerçek kimlik bilgilerini rapora veya eğitim materyaline kopyalamayın; kanıt zincirini koruyun ve test sonrası veriyi imha edin.

---

## Sürüm

| Alan | Değer |
|---|---|
| Sürüm | **1.3** |
| Tarih | Aralık 2026 |
| Biçim | A4 · PDF 1.7 · erişilebilir metin katmanı · 830 yer imi |
| Lisans | **AGPL-3.0-only** (GNU Affero Genel Kamu Lisansı, sürüm 3) |
| Dil | Türkçe; İngilizce terim, kısaltma ve araç alanları özgün biçimleriyle |
| Kapsam | 9 kısım · 60 bölüm · 8 ek · 276 kaynak |

Sürüm 1.3 kapsamında eklenenler: kurumsal uç nokta artefaktları (DSRM, SCCM ağ erişim hesabı, istemci sırları), Exchange proxy ailesi (ProxyLogon/ProxyShell), PSO ve Entra Password Protection, `kubeconfig`, belge depoları (Elasticsearch/CouchDB/Cassandra), honeytoken ve parolasız geçiş, FIDO2 attestation, klavye yürüyüşü aday üretimi, targeted Kerberoasting, Golden gMSA, skeleton key, DCC1, BitLocker TPM+PIN, eCryptfs, BitB/BitM, Ansible Vault ve 27.6'da WiFiAngel TUI orkestrasyonu.

---

## Geri bildirim

Hata, eksik veya güncelliğini yitirmiş bir bölüm bulursanız **bölüm numarası ve sayfa numarasıyla** birlikte bildirin; düzeltme sonraki sürüme girer.

- Issue açın: <https://github.com/cumakurt/parola_kirma_teknikleri/issues>
- E-posta: cumakurt@gmail.com
- LinkedIn: [linkedin.com/in/cuma-kurt-34414917](https://www.linkedin.com/in/cuma-kurt-34414917/)

Bağlantılar 5 Aralık 2026 tarihinde kontrol edilmiştir. Bazı yayıncı ve ticari platformlar otomatik istemcilere HTTP 403 döndürebilir; bu, bağlantının tarayıcıda geçersiz olduğu anlamına gelmez.

---

## Lisans

Bu kitap **GNU Affero Genel Kamu Lisansı, sürüm 3 — `AGPL-3.0-only`** altında yayımlanmıştır. "veya sonrası" seçeneği sunulmaz; lisans sürümü sürüm 3 ile sabittir.

| | |
|---|---|
| SPDX | `AGPL-3.0-only` |
| Tam metin | [`LICENSE`](LICENSE) · <https://www.gnu.org/licenses/agpl-3.0.txt> |
| Telif | Copyright (C) 2026 Cuma KURT |
| Garanti | **Yok** — "olduğu gibi", lisansın 15–17. maddeleri |

Kısaca:

- **Paylaşabilirsiniz:** kopyalayabilir, dağıtabilir ve değiştirebilirsiniz.
- **Koşul:** türev çalışmalar aynı lisansla (AGPL-3.0-only) dağıtılmalı; telif ve lisans bildirimleri korunmalı; değiştirdiğiniz sürümün kaynağı erişilebilir olmalı.
- **Ağ kullanımı (13. madde):** değiştirilmiş sürümü bir ağ hizmeti üzerinden kullandıran taraf, kullanıcılara o sürümün kaynağını sunmakla yükümlüdür.
- **Garanti yok:** yazar, kitabın kullanımından doğan zararlardan sorumlu tutulamaz.

Kitabın *tercih edilen değişiklik biçimi* (Markdown kaynakları ve derleme betikleri) AGPL uyumu için talep üzerine sağlanır: cumakurt@gmail.com.

Alıntı yaparken kitabı adıyla, yazarıyla ve lisansıyla anın:

```text
Kurt, Cuma. Parola Elde Etme ve Kırma Teknikleri, Sürüm 1.3, 2026.
Lisans: AGPL-3.0-only. https://github.com/cumakurt/parola_kirma_teknikleri
```

> Not: AGPL bir yazılım lisansıdır; bir kitaba uygulandığında "kaynak" kavramı kitabın değiştirilebilir biçimi (Markdown dosyaları, şekil ve görsel üreteçleri) olarak yorumlanır. Bu depo yalnızca PDF ve bu tanıtım dosyasını barındırır; kaynak talep üzerine verilir.
