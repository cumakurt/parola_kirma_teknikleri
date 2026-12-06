# Parola Elde Etme ve Kırma: Araç Envanteri

Bu belge, **Parola Elde Etme ve Kırma Teknikleri** kitabında adı geçen araçların tam listesini ve
kitapta kullanılmayan ama aynı işlerde yaygın olarak bilinen araçları alfabetik olarak toplar.
Amaç, okuyucunun bir yöntemi okurken hangi aracı nereden edineceğini tek yerde bulmasıdır.

- **Kitapta kullanılan:** 214 araç/kaynak
- **Kitapta kullanılmayan, bilinen:** 97 araç
- Sıralama Türk alfabesine göredir (a, b, c, ç, d ...).
- Bağlantılar 5 Aralık 2026 tarihinde kontrol edilmiştir. Bazı üretici ve SourceForge sayfaları
  otomatik istemcilere HTTP 403 döndürebilir; bağlantı normal tarayıcıda açılır.
- "Ne için" sütunu, aracın bu kitaptaki işlevini veya genel kullanım amacını tek satırda özetler;
  kurulum ve parametre ayrıntısı için ilgili bölüme bakın.

> **Yasal sınır:** Buradaki araçların tamamı yalnızca yazılı yetkilendirme altında, kendi
> laboratuvarınızda veya açıkça izin verilen sistemlerde kullanılmalıdır. Bağlantılar resmî proje
> sayfalarına işaret eder; üçüncü taraf paket depolarından rastgele ikili dosya indirmeyin.

## 1. Kitapta kullanılan araçlar

| Araç | Ne için kullanılır | Resmî bağlantı |
|---|---|---|
| **1Password 2john** | 1Password kasası hash'ini John biçimine çevirir | <https://github.com/openwall/john/blob/bleeding-jumbo/run/1password2john.py> |
| **7-Zip 2john** | 7-Zip arşivi hash'ini çıkarır | <https://github.com/openwall/john/blob/bleeding-jumbo/run/7z2john.pl> |
| **AADInternals** | Entra ID/AD token, PRT ve tenant keşfi | <https://github.com/Gerenios/AADInternals> |
| **ADB** | Android hata ayıklama köprüsü; yedek ve uygulama verisi erişimi | <https://developer.android.com/tools/adb> |
| **Aircrack-ng** | WEP/WPA el sıkışması kırma | <https://www.aircrack-ng.org/> |
| **Airdecap-ng** | Yakalanan Wi-Fi trafiğini PSK ile çözer | <https://www.aircrack-ng.org/> |
| **Aireplay-ng** | Deauth, ARP replay ve enjeksiyon | <https://www.aircrack-ng.org/> |
| **Airgeddon** | Wi-Fi saldırılarını menüden yürüten çerçeve | <https://github.com/v1s1t0r1sh3r3/airgeddon> |
| **Airmon-ng** | Arayüzü monitor mode'a alır | <https://www.aircrack-ng.org/> |
| **Airodump-ng** | Kablosuz keşif ve paket yakalama | <https://www.aircrack-ng.org/> |
| **Amass** | Alt alan adı ve varlık keşfi | <https://github.com/owasp-amass/amass> |
| **Ansible Vault** | Playbook sırlarını şifreler; çevrimdışı parola denemesi | <https://docs.ansible.com/ansible/latest/vault_guide/vault.html> |
| **APKTool** | APK dosyalarını çözer ve yeniden paketler | <https://apktool.org/> |
| **Arpspoof (dsniff)** | ARP zehirleme ile trafiği araya alır | <https://github.com/dugsong/dsniff> |
| **Asleap** | MSCHAPv2/LEAP yanıtını çevrimdışı dener | <https://github.com/joswr1ght/asleap> |
| **Autopsy** | Disk görüntüsünde adli analiz | <https://www.autopsy.com/> |
| **awk** | Metin/alan işleme; sızıntı kümesinde kalıp sayımı | <https://www.gnu.org/software/gawk/> |
| **AWS CLI** | Bulut kimliği, STS ve IAM sorguları | <https://aws.amazon.com/cli/> |
| **Azure CLI (az)** | Entra/Azure kimlik ve kaynak sorgusu | <https://learn.microsoft.com/cli/azure/> |
| **base64** | Base64 kodlama/çözme | <https://www.gnu.org/software/coreutils/> |
| **Bettercap** | ARP/DNS spoof, HTTP yakalama ve Wi-Fi MITM | <https://www.bettercap.org/> |
| **Bitlocker2hashcat** | BitLocker hash'ini hashcat 22100 biçimine çevirir | <https://github.com/hashcat/hashcat/blob/master/tools/bitlocker2hashcat.py> |
| **Bitlocker2john** | BitLocker kurtarma parolası/parola hash'ini çıkarır | <https://github.com/openwall/john/blob/bleeding-jumbo/run/bitlocker2john.py> |
| **Bitwarden2john** | Bitwarden kasa hash'ini çıkarır (John) | <https://github.com/openwall/john/tree/bleeding-jumbo/run> |
| **BloodHound** | AD saldırı yollarını grafik olarak analiz eder | <https://github.com/SpecterOps/BloodHound> |
| **Bully** | WPS PIN denemesi (reaver alternatifi) | <https://github.com/aanarchyy/bully> |
| **Burp Suite** | Web uygulaması test proxy'si | <https://portswigger.net/burp> |
| **Censys** | İnternet varlığı ve sertifika araması | <https://censys.com/> |
| **Certipy** | AD CS keşfi, ESC aileleri ve sertifika talebi | <https://github.com/ly4k/Certipy> |
| **CeWL** | Hedef siteden kelime listesi üretir | <https://github.com/digininja/CeWL> |
| **Chainbreaker** | macOS Keychain veritabanını çözer | <https://github.com/n0fate/chainbreaker> |
| **cmdkey** | Windows kayıtlı kimlik bilgilerini listeler/ekler | <https://learn.microsoft.com/windows-server/administration/windows-commands/cmdkey> |
| **Coercer** | Windows kimlik doğrulama zorlama (coercion) | <https://github.com/p0dalirius/Coercer> |
| **Combinator** | İki kelime listesini çaprazlar | <https://github.com/hashcat/hashcat-utils> |
| **crt.sh** | Sertifika şeffaflık kayıtlarında alt alan adı arar | <https://crt.sh/> |
| **Crunch** | Desen tabanlı kelime listesi üretir | <https://sourceforge.net/projects/crunch-wordlist/> |
| **Cryptsetup** | LUKS başlığını inceler ve yedekler | <https://gitlab.com/cryptsetup/cryptsetup> |
| **CUPP** | Kişi profiline özgü kelime listesi üretir | <https://github.com/Mebus/cupp> |
| **curl** | HTTP istekleri, API ve k-anonymity sorguları | <https://curl.se/> |
| **CyberChef** | Kodlama, hash ve şifre çözme atölyesi | <https://gchq.github.io/CyberChef/> |
| **DC3dd** | Adli bütünlük için dd varyantı | <https://sourceforge.net/projects/dc3dd/> |
| **dd** | Disk/birim görüntüsü alır | <https://www.gnu.org/software/coreutils/> |
| **DeepSound** | Ses dosyası steganografisi | <http://jpinsoft.net/deepsound/> |
| **DFS Coerce** | DFSR üzerinden kimlik doğrulama zorlama | <https://github.com/Wh04m1001/DFSCoerce> |
| **Dislocker** | Linux'ta BitLocker birimini bağlar | <https://github.com/Aorimn/dislocker> |
| **dnsx** | DNS sorgu ve çözümleme aracı | <https://github.com/projectdiscovery/dnsx> |
| **Docker** | Konteyner imajı ve çalışma zamanı incelemesi | <https://www.docker.com/> |
| **dsregcmd** | Windows/Entra cihaz kayıt durumunu gösterir | <https://learn.microsoft.com/entra/identity/devices/> |
| **EAPHammer** | Rogue 802.1X/AP ve kimlik bilgisi yakalama | <https://github.com/s0lst1c3/eaphammer> |
| **eCryptfs utilities** | Linux ev dizini şifrelemesini açar ve sarar | <https://www.ecryptfs.org/> |
| **etcdctl** | Kubernetes etcd anahtar-değer deposu istemcisi | <https://github.com/etcd-io/etcd> |
| **Ettercap** | LAN ortadaki adam saldırı takımı | <https://www.ettercap-project.org/> |
| **Evilginx2** | Gerçek zamanlı AiTM kimlik avı proxy'si | <https://github.com/kgretzky/evilginx2> |
| **ExifTool** | Dosya üst verisi ve gömülü bilgi okur | <https://exiftool.org/> |
| **FFuf** | Web dizin ve parametre bulanıklama | <https://github.com/ffuf/ffuf> |
| **Firefox Decrypt** | Firefox profilinden kayıtlı parolaları çıkarır | <https://github.com/unode/firefox_decrypt> |
| **Fluxion** | Evil twin ve captive portal akışı | <https://github.com/FluxionNetwork/fluxion> |
| **Frida** | Çalışan uygulamada dinamik enstrümantasyon | <https://frida.re/> |
| **gcloud** | Google Cloud kimlik ve kaynak sorgusu | <https://cloud.google.com/sdk> |
| **Git** | Sürüm geçmişi ve rev-list ile sır taraması | <https://git-scm.com/> |
| **Gitleaks** | Depo ve dosyalarda sır taraması | <https://github.com/gitleaks/gitleaks> |
| **GNU Coreutils (head, tail, sort, cut, tee, sleep)** | Çıktıyı bölme, sıralama, sayma ve boru hattı yardımcıları | <https://www.gnu.org/software/coreutils/> |
| **Gobuster** | Dizin, DNS ve vhost keşfi | <https://github.com/OJ/gobuster> |
| **Gophish** | Kimlik avı kampanya yönetimi | <https://github.com/gophish/gophish> |
| **GPG** | Şifreleme, imza ve kanıt arşivi | <https://gnupg.org/> |
| **gpg2john** | GPG özel anahtar hash'ini çıkarır | <https://github.com/openwall/john/tree/bleeding-jumbo/run> |
| **grep** | Desen arama ve günlük filtresi | <https://www.gnu.org/software/grep/> |
| **HackRF** | Yazılım tanımlı radyo ile RF yakalama | <https://greatscottgadgets.com/hackrf/> |
| **Hashcat** | GPU/CPU ile çevrimdışı parola kırma | <https://hashcat.net/hashcat/> |
| **Hashcat-utils** | combinator, cap2hccapx ve yardımcı filtreler | <https://github.com/hashcat/hashcat-utils> |
| **HashID** | Hash biçimi için algoritma adayları listeler | <https://github.com/psypanda/hashID> |
| **hashpump** | Hash length-extension saldırısı (arşivlenmiş kaynak) | <https://web.archive.org/web/20210225041755/https://github.com/bwall/HashPump> |
| **Hashtopolis** | Dağıtık kırma işlerini yönetir | <https://github.com/hashtopolis/server> |
| **hccapx2john** | hcxpcapng/hccapx dosyasını John biçimine çevirir | <https://github.com/openwall/john/tree/bleeding-jumbo/run> |
| **hcxdumptool** | PMKID/EAPOL yakalama | <https://github.com/ZerBea/hcxdumptool> |
| **hcxhashtool** | 22000 hash dosyasını filtreler ve dönüştürür | <https://github.com/ZerBea/hcxtools> |
| **hcxpcapngtool** | pcapng'yi hashcat 22000/John biçimine çevirir | <https://github.com/ZerBea/hcxtools> |
| **hcxpsktool** | Hedefe özgü WPA PSK adayları üretir | <https://github.com/ZerBea/hcxtools> |
| **Holehe** | E-posta adresinin kayıtlı olduğu servisleri bulur | <https://github.com/megadose/holehe> |
| **Hostapd** | Yazılımsal erişim noktası ve RADIUS istemcisi | <https://w1.fi/hostapd/> |
| **hostapd-mana** | Rogue AP ve EAP kimlik bilgisi yakalama | <https://github.com/sensepost/hostapd-mana> |
| **htpasswd** | bcrypt/APR1 parola kaydı üretir (test) | <https://httpd.apache.org/docs/current/programs/htpasswd.html> |
| **httpx** | HTTP servis keşfi ve parmak izi | <https://github.com/projectdiscovery/httpx> |
| **Hydra** | Çevrimiçi parola deneme aracı | <https://github.com/vanhauser-thc/thc-hydra> |
| **iconv** | Karakter kodlaması dönüşümü (Türkçe -> ASCII) | <https://www.gnu.org/software/libiconv/> |
| **IKE-scan** | IPsec keşfi ve aggressive-mode PSK yakalama | <https://github.com/royhills/ike-scan> |
| **Impacket** | AD/Kerberos/SMB araçları: secretsdump, ntlmrelayx, GetUserSPNs, GetNPUsers | <https://github.com/fortra/impacket> |
| **Info-ZIP (unzip, zipinfo)** | ZIP içeriğini listeler/açar | <https://infozip.sourceforge.net/> |
| **iTunes Backup 2john** | iOS yedek hash'ini çıkarır | <https://github.com/openwall/john/blob/bleeding-jumbo/run/itunes_backup2john.pl> |
| **John the Ripper (jumbo)** | Çevrimdışı parola kırma ve 2john ekosistemi | <https://www.openwall.com/john/> |
| **jq** | JSON ayrıştırma ve rapor alanlarını seçme | <https://jqlang.github.io/jq/> |
| **jwt_tool** | JWT analizi, manipülasyonu ve testi | <https://github.com/ticarpi/jwt_tool> |
| **KeePass2john** | KeePass KDBX hash'ini çıkarır | <https://github.com/openwall/john/tree/bleeding-jumbo/run> |
| **KeePassXC** | Açık kaynak parola kasası (test hedefi) | <https://keepassxc.org/> |
| **Kerbrute** | Kerberos kullanıcı numaralandırma ve spraying | <https://github.com/ropnop/kerbrute> |
| **Kismet** | Kablosuz keşif, yakalama ve WIDS | <https://www.kismetwireless.net/> |
| **kubectl** | Kubernetes API istemcisi | <https://kubernetes.io/docs/tasks/tools/> |
| **kube-bench** | Kubernetes CIS sertleştirme denetimi | <https://github.com/aquasecurity/kube-bench> |
| **KWallet** | KDE cüzdanı; Linux tarayıcı anahtarı | <https://invent.kde.org/plasma/kwallet> |
| **LAPSToolkit** | LAPS parola erişimini denetler | <https://github.com/leoloobeek/LAPSToolkit> |
| **libimobiledevice** | iOS yedek ve cihaz erişimi (idevicebackup2) | <https://libimobiledevice.org/> |
| **LibreOffice2john** | ODF/LibreOffice belgesi hash'ini çıkarır | <https://github.com/openwall/john/blob/bleeding-jumbo/run/libreoffice2john.py> |
| **Luks2hashcat** | LUKS hash'ini hashcat 34100/29511 biçimine çevirir | <https://github.com/hashcat/hashcat/blob/master/tools/luks2hashcat.py> |
| **Luks2john** | LUKS hash'ini John biçimine çevirir | <https://github.com/openwall/john/blob/bleeding-jumbo/run/luks2john.py> |
| **MailSniper** | Exchange/OWA keşfi ve parola püskürtme | <https://github.com/dafthack/MailSniper> |
| **Maskprocessor** | Maske tabanlı aday üretir | <https://github.com/hashcat/maskprocessor> |
| **Masscan** | Yüksek hızlı port taraması | <https://github.com/robertdavidgraham/masscan> |
| **MDK4** | Wi-Fi deauth/beacon flood testleri | <https://github.com/aircrack-ng/mdk4> |
| **Medusa** | Paralel çevrimiçi kimlik denemesi | <https://github.com/jmk-foofus/medusa> |
| **Mentalist** | Görsel kelime listesi üretim aracı | <https://github.com/sc0tfree/mentalist> |
| **Metasploit** | İstismar çerçevesi ve yardımcı modüller (IPMI vb.) | <https://www.metasploit.com/> |
| **Mimikatz** | Windows bellek ve DPAPI kimlik çıkarma | <https://github.com/gentilkiwi/mimikatz> |
| **mitm6** | DHCPv6/WPAD ile MITM ve relay | <https://github.com/dirkjanm/mitm6> |
| **mitmproxy** | HTTPS trafiğini yakalama ve değiştirme | <https://mitmproxy.org/> |
| **MobSF** | Mobil uygulama güvenlik analizi | <https://github.com/MobSF/Mobile-Security-Framework-MobSF> |
| **Modlishka** | Ters proxy tabanlı kimlik avı | <https://github.com/drk1wi/Modlishka> |
| **mstsc** | Windows Uzak Masaüstü istemcisi | <https://learn.microsoft.com/windows-server/remote/remote-desktop-services/> |
| **MySQL client** | Veritabanı kullanıcı ve hash sorgusu | <https://dev.mysql.com/downloads/> |
| **Naabu** | Hızlı port keşfi | <https://github.com/projectdiscovery/naabu> |
| **Name-That-Hash** | Hash türü tahmini | <https://github.com/bee-san/Name-That-Hash> |
| **Ncrack** | Ağ kimlik doğrulaması için brute force | <https://nmap.org/ncrack/> |
| **NetExec (nxc)** | SMB/LDAP/WinRM üzerinde AD işlemleri | <https://github.com/Pennyw0rth/NetExec> |
| **Nmap** | Port, servis ve NSE betik keşfi | <https://nmap.org/> |
| **nmcli** | NetworkManager ile ağ/Wi-Fi profili yönetimi | <https://networkmanager.dev/docs/api/latest/nmcli.html> |
| **ntlmrelayx** | NTLM relay dinleyicisi (Impacket) | <https://github.com/fortra/impacket> |
| **Nuclei** | Şablon tabanlı zafiyet taraması | <https://github.com/projectdiscovery/nuclei> |
| **NVIDIA-smi** | GPU kapasitesi ve güç tüketimi izleme | <https://www.nvidia.com/> |
| **Oathtool** | TOTP/HOTP kodlarını üretir ve doğrular | <https://www.nongnu.org/oath-toolkit/> |
| **Office2john** | Office belgesi hash'ini çıkarır | <https://github.com/openwall/john/blob/bleeding-jumbo/run/office2john.py> |
| **OpenSSH (ssh-add, ssh-keygen)** | SSH anahtarı, ajan ve sertifika işlemleri | <https://www.openssh.com/> |
| **OpenSSL** | Hash, şifreleme ve sertifika işlemleri | <https://www.openssl.org/> |
| **OpenVPN** | VPN tüneli ve istemci profili | <https://openvpn.net/community/> |
| **PACK** | Kelime listesi istatistiği ve kural üretimi | <https://github.com/iphelix/pack> |
| **Pacu** | AWS ortamında yetki keşfi ve istismar | <https://github.com/RhinoSecurityLabs/pacu> |
| **Patator** | Modüler çevrimiçi kimlik denemesi | <https://github.com/lanjelot/patator> |
| **pcap2john** | Wi-Fi pcap dosyasını John biçimine çevirir | <https://github.com/openwall/john/blob/bleeding-jumbo/run/pcap2john.py> |
| **PCILeech** | DMA ile bellek erişimi | <https://github.com/ufrisk/pcileech> |
| **pdf2john** | PDF hash'ini çıkarır | <https://github.com/openwall/john/blob/bleeding-jumbo/run/pdf2john.pl> |
| **PDFCrack** | PDF parolası kurtarma | <https://sourceforge.net/projects/pdfcrack/> |
| **Pem2john** | PEM özel anahtar hash'ini çıkarır | <https://github.com/openwall/john/blob/bleeding-jumbo/run/pem2john.py> |
| **PetitPotam** | EFSRPC ile kimlik doğrulama zorlama | <https://github.com/topotam/PetitPotam> |
| **Pixiewps** | WPS Pixie Dust saldırısı | <https://github.com/wiire-a/pixiewps> |
| **plutil** | macOS plist dosyalarını okur/dönüştürür | <https://ss64.com/mac/plutil.html> |
| **Poppler (pdfinfo)** | PDF üst verisi ve şifreleme durumu | <https://poppler.freedesktop.org/> |
| **pp64 (princeprocessor)** | PRINCE zincirleriyle aday üretir | <https://github.com/hashcat/princeprocessor> |
| **Proxmark3** | RFID/NFC kart okuma ve klonlama testi | <https://github.com/RfidResearchGroup/proxmark3> |
| **proxychains-ng** | TCP bağlantılarını SOCKS üzerinden yönlendirir | <https://github.com/rofl0r/proxychains-ng> |
| **psk-crack** | IKE aggressive-mode PSK dener | <https://github.com/royhills/ike-scan> |
| **putty2john** | PuTTY özel anahtar hash'ini çıkarır | <https://github.com/openwall/john/tree/bleeding-jumbo/run> |
| **pydictor** | Kelime listesi ve kural üretimi | <https://github.com/LandGrey/pydictor> |
| **pypykatz** | Python ile LSASS/Mimikatz muadili | <https://github.com/skelsec/pypykatz> |
| **Python 3** | Dönüştürme, normalizasyon ve otomasyon betikleri | <https://www.python.org/> |
| **pyWhisker** | Shadow Credentials saldırısı | <https://github.com/ShutdownRepo/pyWhisker> |
| **QPDF** | PDF şifreleme ve izinlerini inceler | <https://qpdf.sourceforge.io/> |
| **rar2john** | RAR arşivi hash'ini çıkarır | <https://github.com/openwall/john/tree/bleeding-jumbo/run> |
| **Reaver** | WPS PIN denemesi | <https://github.com/t6x/reaver-wps-fork-t6x> |
| **Responder** | LLMNR/NBT-NS/mDNS zehirleme ve hash yakalama | <https://github.com/lgandx/Responder> |
| **ROADtools** | Entra ID/AD Graph keşfi | <https://github.com/dirkjanm/ROADtools> |
| **RockYou (Kali wordlist)** | Sızıntı kökenli referans kelime listesi | <https://www.kali.org/tools/wordlists/> |
| **rpcclient** | SMB/RPC üzerinden kullanıcı ve politika sorgusu | <https://www.samba.org/> |
| **rpcdump** | RPC uç noktalarını listeler | <https://github.com/fortra/impacket> |
| **Rubeus** | Kerberos bileti ve roasting işlemleri | <https://github.com/GhostPack/Rubeus> |
| **Scapy** | Paket üretimi ve analizi | <https://scapy.net/> |
| **scutil** | macOS ağ ve sistem yapılandırması sorgusu | <https://ss64.com/mac/scutil.html> |
| **secretsdump** | SAM/LSA/NTDS'ten hash çıkarır | <https://github.com/fortra/impacket> |
| **secret-tool** | libsecret/GNOME Keyring sorgusu | <https://gitlab.gnome.org/GNOME/libsecret> |
| **Security (macOS)** | Keychain komut satırı erişimi | <https://ss64.com/mac/security.html> |
| **sed** | Metin dönüştürme ve temizleme | <https://www.gnu.org/software/sed/> |
| **SharpDPAPI** | Windows DPAPI sırlarını çıkarır | <https://github.com/GhostPack/SharpDPAPI> |
| **SharpHound** | BloodHound veri toplayıcısı | <https://github.com/SpecterOps/SharpHound> |
| **Sherlock** | Kullanıcı adı OSINT araması | <https://github.com/sherlock-project/sherlock> |
| **Shodan** | İnternete açık servis araması | <https://www.shodan.io/> |
| **Sigma** | Tespit kurallarını farklı SIEM dillerine çevirir | <https://github.com/SigmaHQ/sigma> |
| **smbclient** | SMB paylaşımı ve oturum testi | <https://www.samba.org/> |
| **SpoolSample (PrinterBug)** | Yazıcı birimi üzerinden kimlik doğrulama zorlama | <https://github.com/leechristensen/SpoolSample> |
| **sqlmap** | SQL enjeksiyonu keşfi ve veri çekme | <https://sqlmap.org/> |
| **SQL*Plus** | Oracle kullanıcı ve parola hash'i sorgusu | <https://www.oracle.com/database/technologies/instant-client.html> |
| **ssh2john** | SSH özel anahtar hash'ini çıkarır | <https://github.com/openwall/john/blob/bleeding-jumbo/run/ssh2john.py> |
| **Statsgen** | Kelime listesi istatistiği (PACK bileşeni) | <https://github.com/iphelix/pack> |
| **Steghide** | Veri gizleme/çıkarma | <https://steghide.sourceforge.net/> |
| **strings (binutils)** | İkili dosyalarda okunabilir dizeleri çıkarır | <https://www.gnu.org/software/binutils/> |
| **StrongSwan** | IPsec/IKEv2 sunucu ve istemcisi | <https://www.strongswan.org/> |
| **Subfinder** | Pasif alt alan adı keşfi | <https://github.com/projectdiscovery/subfinder> |
| **Swaks** | SMTP testi ve kimlik doğrulama denemesi | <https://github.com/jetmore/swaks> |
| **tar** | Arşivleme ve kanıt paketleme | <https://www.gnu.org/software/tar/> |
| **tcpdump** | Paket yakalama | <https://www.tcpdump.org/> |
| **telnet** | Legacy düz metin uzak oturum testi | <https://www.gnu.org/software/inetutils/> |
| **theHarvester** | E-posta, alt alan adı ve varlık toplama | <https://github.com/laramies/theHarvester> |
| **Trivy** | Konteyner ve bağımlılık zafiyet/sır taraması | <https://github.com/aquasecurity/trivy> |
| **truecrypt2john** | TrueCrypt/VeraCrypt hash'ini çıkarır | <https://github.com/openwall/john/blob/bleeding-jumbo/run/truecrypt2john.py> |
| **TruffleHog** | Depo ve dosyalarda sır taraması | <https://github.com/trufflesecurity/trufflehog> |
| **tscon** | RDP oturumunu başka oturuma bağlar | <https://learn.microsoft.com/windows-server/administration/windows-commands/tscon> |
| **tshark** | Wireshark komut satırı analizi | <https://www.wireshark.org/> |
| **Ubertooth** | Bluetooth keşfi ve sniffing | <https://github.com/greatscottgadgets/ubertooth> |
| **unshadow** | passwd ve shadow dosyalarını birleştirir | <https://www.openwall.com/john/> |
| **urlscan.io** | URL ve sayfa davranışı analizi | <https://urlscan.io/> |
| **Vault** | Sır kasası; unseal ve break-glass testi | <https://developer.hashicorp.com/vault> |
| **VeraCrypt** | Disk/konteyner şifrelemesi (test hedefi) | <https://www.veracrypt.fr/> |
| **vncpcap2john** | VNC oturum yakalamasından hash çıkarır | <https://github.com/openwall/john/tree/bleeding-jumbo/run> |
| **Volatility 3** | Bellek görüntüsü adli analizi | <https://github.com/volatilityfoundation/volatility3> |
| **wash** | WPS etkin erişim noktalarını bulur | <https://github.com/t6x/reaver-wps-fork-t6x> |
| **WiFiAngel** | Wi-Fi iş akışını TUI üzerinden yürütür; oturum manifesti ve HTML rapor üretir | <https://github.com/cumakurt/wifiangel> |
| **Wifiphisher** | Evil twin ve captive portal | <https://github.com/wifiphisher/wifiphisher> |
| **wifipumpkin3** | Rogue AP ve proxy çerçevesi | <https://github.com/P0cL4bs/wifipumpkin3> |
| **Wifite2** | Wi-Fi saldırılarını otomatikleştirir | <https://github.com/derv82/wifite2> |
| **WireGuard** | Modern VPN tüneli | <https://www.wireguard.com/> |
| **Wireshark** | Paket düzeyinde protokol analizi | <https://www.wireshark.org/> |
| **wpa_supplicant** | 802.1X istemci davranışı ve test | <https://w1.fi/wpa_supplicant/> |
| **wpa_sycophant** | Kurumsal Wi-Fi'da EAP relay | <https://github.com/sensepost/wpa_sycophant> |
| **xfreerdp** | RDP istemcisi; NLA ve pass-the-hash testi | <https://github.com/FreeRDP/FreeRDP> |
| **xmllint** | XML ve SAML assertion doğrulama | <https://gitlab.gnome.org/GNOME/libxml2> |
| **xortool** | XOR şifrelemede anahtar analizi | <https://github.com/hellman/xortool> |
| **Yersinia** | Katman 2 protokol saldırıları | <https://github.com/tomac/yersinia> |
| **zip2john** | ZIP arşivi hash'ini çıkarır | <https://github.com/openwall/john/tree/bleeding-jumbo/run> |

## 2. Kitapta kullanılmayan, bilinen araçlar

Aşağıdaki araçlar kitabın metninde geçmez; aynı saldırı yüzeyini farklı bir uygulama, arayüz veya platformla ele aldıkları için tamamlayıcı envantere alınmıştır. Bir kısmı eski ya da bakımı durmuş araçlardır; yalnızca laboratuvarda ve güncel belgeleriyle birlikte değerlendirilmelidir.

| Araç | Ne için kullanılır | Resmî bağlantı |
|---|---|---|
| **AdFind** | AD nesne ve izin keşfi (LDAP sorguları) | <https://www.joeware.net/freetools/tools/adfind/> |
| **adidnsdump** | AD DNS kayıtlarını döker | <https://github.com/dirkjanm/adidnsdump> |
| **androguard** | Android uygulama statik analizi | <https://github.com/androguard/androguard> |
| **AzureHound** | Entra/Azure saldırı yolu toplayıcısı | <https://github.com/SpecterOps/AzureHound> |
| **BeEF** | Tarayıcı istismar çerçevesi | <https://github.com/beefproject/beef> |
| **Bitwarden CLI** | Bitwarden kasasına komut satırı erişimi | <https://bitwarden.com/help/cli/> |
| **bulk_extractor** | Disk görüntüsünde desen ve sır çıkarımı | <https://github.com/simsong/bulk_extractor> |
| **Cain & Abel** | Windows'ta eski parola kurtarma/dump aracı | <https://web.archive.org/web/2020/https://www.oxid.it/cain.html> |
| **Cellebrite** | Ticari mobil adli çıkarım | <https://cellebrite.com/> |
| **Certify** | AD CS ESC keşfi (.NET) | <https://github.com/GhostPack/Certify> |
| **ChipWhisperer** | Yan kanal ve glitch donanımı | <https://www.newae.com/chipwhisperer> |
| **chntpw** | Windows SAM parolasını sıfırlar/düzenler | <https://pogostick.net/~pnh/ntpasswd/> |
| **CloudMapper** | AWS varlık ve ağ haritalama | <https://github.com/duo-labs/cloudmapper> |
| **CloudSplaining** | AWS IAM politika risk analizi | <https://github.com/salesforce/CloudSplaining> |
| **cowpatty** | WPA-PSK sözlük saldırısı (eski) | <https://github.com/joswr1ght/cowpatty> |
| **CrackMapExec** | AD/SMB toplu işlem aracı (arşiv) | <https://github.com/byt3bl33d3r/CrackMapExec> |
| **CrackQ** | Kuyruk tabanlı hashcat yönetimi | <https://github.com/f0cker/crackq> |
| **CrackStation** | Çevrimiçi hash arama servisi | <https://crackstation.net/> |
| **crowbar** | RDP/SSH/VNC çevrimiçi deneme | <https://github.com/galkan/crowbar> |
| **dashlane2john** | Dashlane kasa hash'ini çıkarır (John) | <https://github.com/openwall/john/blob/bleeding-jumbo/run/dashlane2john.py> |
| **detect-secrets** | Kod tabanında sır taraması | <https://github.com/Yelp/detect-secrets> |
| **DonPAPI** | DPAPI sırlarını uzaktan toplar | <https://github.com/login-securite/DonPAPI> |
| **droopescan** | CMS (Drupal/SilverStripe) taraması | <https://github.com/droope/droopescan> |
| **Elcomsoft** | Ticari parola/disk kurtarma ürünleri | <https://www.elcomsoft.com/> |
| **enum4linux-ng** | SMB/NetBIOS numaralandırma | <https://github.com/cddmp/enum4linux-ng> |
| **Evil-WinRM** | WinRM üzerinden uzak oturum | <https://github.com/Hackplayers/evil-winrm> |
| **ewfacquire** | E01 adli disk görüntüsü alır | <https://github.com/libyal/libewf> |
| **feroxbuster** | Hızlı içerik keşfi | <https://github.com/epi052/feroxbuster> |
| **ForgeCert** | Sertifika sahteleme (.NET) | <https://github.com/GhostPack/ForgeCert> |
| **FTK Imager** | Ticari adli görüntüleme/inceleme | <https://www.exterro.com/> |
| **gMSADumper** | gMSA parola hash'lerini okur | <https://github.com/micahvandeusen/gMSADumper> |
| **Go365** | Microsoft 365 kullanıcı ve spraying | <https://github.com/optiv/Go365> |
| **hashes.com** | Çevrimiçi hash kırma servisi | <https://hashes.com/en/decrypt/hash> |
| **Hashview** | Web arayüzlü kırma yönetimi | <https://github.com/hashview/hashview> |
| **hash_extender** | Hash length-extension saldırısı | <https://github.com/iagox86/hash_extender> |
| **Hindsight** | Chrome tarayıcı adli analizi | <https://github.com/obsidianforensics/hindsight> |
| **Inveigh** | Windows'ta LLMNR/NBNS zehirleme | <https://github.com/Kevin-Robertson/Inveigh> |
| **jadx** | DEX/APK kaynak kodu çözümleme | <https://github.com/skylot/jadx> |
| **Johnny** | John the Ripper için grafik arayüz | <https://openwall.info/wiki/john/johnny> |
| **JoomScan** | Joomla zafiyet taraması | <https://github.com/OWASP/joomscan> |
| **jwt-cracker** | JWT HS256 sırrı için sözlük denemesi | <https://github.com/lmammino/jwt-cracker> |
| **Kekeo** | Kerberos istismar aracı | <https://github.com/gentilkiwi/kekeo> |
| **King Phisher** | Kimlik avı kampanya sunucusu | <https://github.com/securestate/king-phisher> |
| **kube-hunter** | Kubernetes saldırı yüzeyi taraması | <https://github.com/aquasecurity/kube-hunter> |
| **kwprocessor** | Klavye yürüyüşü tabanlı aday üretimi | <https://github.com/hashcat/kwprocessor> |
| **LaZagne** | Uç noktada kayıtlı parolaları toplar | <https://github.com/AlessandroZ/LaZagne> |
| **ldapdomaindump** | LDAP üzerinden AD dökümü | <https://github.com/dirkjanm/ldapdomaindump> |
| **ldapsearch** | LDAP sorguları | <https://www.openldap.org/software/download/> |
| **libreswan** | IPsec/IKEv2 uygulaması | <https://libreswan.org/> |
| **Magnet AXIOM** | Ticari mobil/bilgisayar adli analiz | <https://www.magnetforensics.com/products/magnet-axiom/> |
| **Magnet DumpIt** | Windows bellek görüntüsü alır | <https://www.magnetforensics.com/resources/magnet-dumpit-for-windows/> |
| **maigret** | Kullanıcı adından geniş OSINT profili | <https://github.com/soxoj/maigret> |
| **MemProcFS** | Bellek görüntüsünü dosya sistemi gibi bağlar | <https://github.com/ufrisk/MemProcFS> |
| **MFASweep** | MFA zorunluluğunu servis bazında test eder | <https://github.com/dafthack/MFASweep> |
| **MSOLSpray** | Entra/Office 365 parola püskürtme | <https://github.com/dafthack/MSOLSpray> |
| **NoSQLMap** | NoSQL enjeksiyonu testi | <https://github.com/codingo/NoSQLMap> |
| **o365spray** | Microsoft 365 kullanıcı doğrulama/spraying | <https://github.com/0xZDH/o365spray> |
| **objection** | Mobil uygulamada Frida tabanlı test | <https://github.com/sensepost/objection> |
| **onesixtyone** | SNMP community taraması | <https://www.kali.org/tools/onesixtyone/> |
| **OnlineHashCrack** | Ücretli çevrimiçi kırma servisi | <https://www.onlinehashcrack.com/> |
| **openssl2john** | OpenSSL şifreli dosya hash'ini çıkarır | <https://github.com/openwall/john/blob/bleeding-jumbo/run/openssl2john.py> |
| **ophcrack** | Rainbow tablo ile LM/NTLM kırma | <https://ophcrack.sourceforge.io/> |
| **PassTheCert** | Sertifika ile LDAP/SMB kimlik doğrulama | <https://github.com/AlmondOffSec/PassTheCert> |
| **Passware Kit** | Ticari dosya/disk parola kurtarma | <https://www.passware.com/> |
| **peirates** | Kubernetes'te yetki yükseltme | <https://github.com/inguardians/peirates> |
| **PMapper** | AWS IAM yetki grafiği | <https://github.com/nccgroup/PMapper> |
| **PowerView** | AD keşif betiği (PowerSploit) | <https://github.com/PowerShellMafia/PowerSploit> |
| **pwdump** | Windows SAM hash dump (eski) | <https://sourceforge.net/projects/fgdump/> |
| **pyrit** | WPA-PSK GPU kırma (eski) | <https://github.com/JPaulMora/Pyrit> |
| **RainbowCrack** | Rainbow tablo üretimi ve kırma | <https://www.kali.org/tools/rainbowcrack/> |
| **rdesktop** | Klasik RDP istemcisi | <https://github.com/rdesktop/rdesktop> |
| **RDPassSpray** | RDP parola püskürtme | <https://github.com/xFreed0m/RDPassSpray> |
| **Rekall** | Bellek adli analiz çerçevesi | <https://github.com/google/rekall> |
| **Ruler** | Exchange/MAPI üzerinden kural ve form istismarı | <https://github.com/sensepost/ruler> |
| **samdump2** | Windows SAM'den hash çıkarır | <https://sourceforge.net/projects/ophcrack/files/samdump2/> |
| **ScoutSuite** | Çoklu bulut güvenlik denetimi | <https://github.com/nccgroup/ScoutSuite> |
| **Seatbelt** | Windows güvenlik yapılandırma keşfi | <https://github.com/GhostPack/Seatbelt> |
| **SecLists** | Kırma ve fuzzing için kelime listeleri | <https://github.com/danielmiessler/SecLists> |
| **SecretFinder** | JS dosyalarında sır/API anahtarı arar | <https://github.com/m4ll0k/SecretFinder> |
| **SessionGopher** | Kayıtlı oturum ve parola artefaktlarını bulur | <https://github.com/Arvanaghi/SessionGopher> |
| **ShadowCoerce** | Kimlik doğrulama zorlama (shadow copy) | <https://github.com/ShutdownRepo/ShadowCoerce> |
| **shhgit** | Git geçmişinde sır taraması | <https://github.com/eth0izzle/shhgit> |
| **signal2john** | Signal masaüstü yerel veritabanı hash'ini çıkarır | <https://github.com/openwall/john/tree/bleeding-jumbo/run> |
| **snmpcheck** | SNMP bilgi toplama | <https://www.nothink.org/codes/snmpcheck/> |
| **snmpwalk** | SNMP MIB yürüyüşü | <https://www.net-snmp.org/> |
| **SprayingToolkit** | OWA/Lync/ADFS parola püskürtme | <https://github.com/byt3bl33d3r/SprayingToolkit> |
| **SSH-Audit** | SSH sunucu yapılandırma denetimi | <https://github.com/jtesta/ssh-audit> |
| **stegseek** | Steghide parolasını hızlıca kırar | <https://github.com/RickdeJager/stegseek> |
| **TeamFiltration** | Entra ID kullanıcı keşfi ve token toplama | <https://github.com/Flangvik/TeamFiltration> |
| **telegram2john** | Telegram masaüstü yerel veritabanı hash'ini çıkarır | <https://github.com/openwall/john/tree/bleeding-jumbo/run> |
| **TREVORspray** | Dağıtık Microsoft parola püskürtme | <https://github.com/blacklanternsecurity/TREVORspray> |
| **truecrack** | TrueCrypt parola kırma (GPU) | <https://github.com/lvaccaro/truecrack> |
| **weakpass** | Büyük sızdırılmış parola listeleri | <https://weakpass.com/> |
| **wfuzz** | Web fuzzing | <https://github.com/xmendez/wfuzz> |
| **WinPmem** | Windows bellek görüntüsü alır | <https://github.com/Velocidex/WinPmem> |
| **WPScan** | WordPress zafiyet ve kullanıcı taraması | <https://github.com/wpscanteam/wpscan> |
| **Xmount** | Disk görüntüsünü sanal disk olarak bağlar | <https://www.kali.org/tools/xmount/> |

## 3. Bilinçli olarak listelenmeyenler

- **Infostealer ve truva atı ürünleri** (RedLine, Lumma, Vidar, Raccoon ve benzerleri) ile
  bunların satıldığı pazar yerleri: indirme bağlantısı verilmez. Bu yazılımlar parola elde etmenin
  teknik aracı değil, doğrudan kötü amaçlı yazılımdır; savunma tarafında yalnızca IOC ve tespit
  kuralı olarak ele alınır (Bölüm 31 ve 57).
- **Kırık veya kimlik avı amaçlı klon siteler**: bağlantı verilmez.
- **Ticari "kırma hizmeti" vaadiyle kişisel hash yüklemeyi isteyen rastgele siteler**: hash'ler
  müşteri verisidir; yetkisiz üçüncü tarafa yüklenmesi sözleşme ve KVKK ihlali doğurabilir
  (Bölüm 40 ve 58).

## 4. Hızlı seçim rehberi

| İş | İlk bakılacak araç |
|---|---|
| Çevrimdışı hash kırma | hashcat, John the Ripper |
| Hash biçimini tanıma | hashcat --identify, hashid, Name-That-Hash |
| Arşiv/belge/disk hash'i çıkarma | zip2john, rar2john, 7z2john, office2john, pdf2john, bitlocker2hashcat, luks2hashcat |
| Kelime listesi ve kural üretimi | CeWL, CUPP, crunch, PACK, maskprocessor, princeprocessor |
| Çevrimiçi parola deneme | Hydra, Medusa, Patator, Ncrack |
| AD/Kerberos | Impacket, NetExec, Kerbrute, Rubeus, BloodHound, Certipy |
| Windows kimlik çıkarma | Mimikatz, pypykatz, secretsdump, SharpDPAPI |
| Ağ yakalama ve relay | Responder, mitm6, ntlmrelayx, Bettercap |
| Wi-Fi | aircrack-ng, hcxdumptool/hcxpcapngtool, Reaver, Wifite2, WiFiAngel, EAPHammer |
| Bulut ve konteyner | AWS CLI, Azure CLI, gcloud, kubectl, Pacu, ROADtools, Trivy |
| Adli bellek/disk | Volatility 3, Autopsy, dc3dd, Magnet DumpIt |
