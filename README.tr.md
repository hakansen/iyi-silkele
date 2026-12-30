<img src="assets/silkele.svg" width="96" alt="">

# Silkele

[English](README.md) · **Türkçe**

Eski projelerde kalan `node_modules`, `target`, `bin` gibi klasörleri bulup Geri Dönüşüm Kutusu'na taşıyan bir Windows programı. Tararken ne kadar yer açılacağını canlı gösterir. [iyi](https://iyi.dev) dili ve [kilim](https://github.com/Tuntii/kilim) ile yazıldı. Windows dili Türkçe ise Türkçe, değilse İngilizce açılır.

![Silkele, örnek projelerle](docs/main.tr.jpg)

## İndirme

`Silkele.exe` dosyası [Releases](https://github.com/hakansen/iyi-silkele/releases/latest) sayfasında, 64 bit Windows 10 ve 11 için. Kurulumu yok. Kod imzası olmadığı için SmartScreen ilk açılışta uyarabilir: **Ek bilgi > Yine de çalıştır**. İndirdiğin dosyayı yanındaki `SHA256SUMS.txt` ile karşılaştırabilirsin.

## Kullanım

- **Klasör ya da disk seç** ile taranacak yeri göster. Alt klasörlere de bakılır.
- Sağdaki panel taranan boyutu, açılabilecek alanı ve diskteki boş alanın ne olacağını tarama sürerken çizer.
- Taşınacakları işaretle, **Seçilenleri taşı** de. Önce sorar. Süzgeç ya da arama yüzünden görünmeyen satırlar işaretli olsa da taşınmaz. Taşıma sürerken altta hangi klasörün kutuya gittiği ve kaç tane kaldığı görünür.
- **Eskiler (3 ay+)** son üç ayda değişmemiş projeleri, **1 GB üstü** büyük klasörleri gösterir.
- Satıra sağ tıklayınca klasörü açabilir, yolunu kopyalayabilir ya da projeyi hep atlayabilirsin.
- **Rapor oluştur** sonucu tek bir web sayfası olarak kaydeder. Sayfadaki bağlantılar klasörleri açar.
- Tarama sürerken o an okunan klasör durum çubuğunda yazar. Bilgi düğmesi (i) programı, geliştiriciyi ve kullanılan araçları gösterir.
- Yer, Geri Dönüşüm Kutusu'nu boşaltınca açılır.
- Ctrl+O klasör seçer, Ctrl+F aramaya gider, F5 yeniden tarar. Listede oklar gezer, boşluk işaretler, Enter klasörü açar.

## Neleri bulur

| Tür | Klasör | Yanında aranan |
| --- | --- | --- |
| Node.js | `node_modules`, `.next` | `package.json` |
| Rust | `target` | `Cargo.toml` |
| Maven | `target` | `pom.xml` |
| Gradle | `build`, `.gradle` | `build.gradle` ya da `build.gradle.kts` |
| .NET | `bin`, `obj` | proje dosyası ve `obj\project.assets.json` |
| Python | `.venv`, `venv` | `requirements.txt` ya da `pyproject.toml` |

Yanında bu dosyalar yoksa klasör listeye girmez. Taşımadan hemen önce bir kez daha bakılır.

## Derleme

Windows 10 veya 11, iyi 0.22.0 ve Visual C++ derleme araçları gerekir.

```powershell
iyi build --release silkele.iyi -o Silkele.exe
.\Silkele.exe D:\projeler
```

Testler: `iyi test test`. Biri küçük bir deneme klasörünü Geri Dönüşüm Kutusu'na taşır.

## Sınırlar

- `bin` ya da `target` içine elle koyduğun dosyalar da klasörle birlikte gider. Kutuyu boşaltmadan önce geri alabilirsin.
- Ağ ve USB sürücülerinde kutu olmadığı için oradaki klasörler listelenir ama taşınmaz.
- Windows, Program Files, AppData ve adı noktayla başlayan klasörlere girilmez, taranan boyuta da katılmaz. Bağlantılar (junction) izlenmez.
- Boyut, dosya boyutlarının toplamıdır. pnpm gibi araçların paylaştığı dosyalar da sayılır, açılan yer daha az olabilir.
- Atlanan projeler `%LOCALAPPDATA%\Silkele\atlananlar.txt` dosyasında durur.

## Geliştirici

[hakan.sen.com.tr](https://hakan.sen.com.tr) · [github.com/hakansen](https://github.com/hakansen)

## Lisans

[MIT](LICENSE). Başkalarına ait bölümler [THIRD-PARTY.txt](THIRD-PARTY.txt) dosyasında.
