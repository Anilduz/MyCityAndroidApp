# MyCity

An Android app that lists Turkey's provinces and opens a detail page with the city's photo, licence plate code and a short description. Built in Java as my graduation project.

🇹🇷 [Türkçe açıklama](#türkçe)

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-API%2023%2B-3DDC84?logo=android&logoColor=white)

<p>
  <img src="docs/screenshots/list.png" alt="Province list" width="260">
  <img src="docs/screenshots/detail.png" alt="City detail" width="260">
</p>

## How it works

- `MainActivity` builds the province list and shows it in a `ListView`
- `Sehir` is the city model: name, plate code, description, image
- Tapping a row opens `DetailActivity` with the selected city's image and text

```
MyCity/app/src/main/java/com/example/mycity
├── MainActivity.java     province list
├── DetailActivity.java   city detail screen
└── Sehir.java            city model
```

## Build

Open the `MyCity` folder in Android Studio and run on an emulator or device (min SDK 23).

```bash
cd MyCity
./gradlew assembleDebug
```

Project background: [docs/project-proposal.md](docs/project-proposal.md).

## Possible improvements

- `RecyclerView` with a `ViewHolder` instead of `ListView`
- Pass the city id through the `Intent` instead of a static field
- Load city data from a JSON asset instead of code

## Türkçe

**MyCity**, Türkiye'nin illerini listeleyen ve seçilen ilin fotoğrafını, plaka kodunu ve kısa bir açıklamasını gösteren bir Android uygulamasıdır. Bitirme projem olarak Java ile geliştirdim.

### Nasıl çalışıyor?

- `MainActivity` il listesini oluşturur ve bir `ListView` içinde gösterir.
- `Sehir` şehir modelidir: ad, plaka kodu, açıklama ve resim.
- Bir satıra dokunulduğunda `DetailActivity` seçilen şehrin resmi ve açıklamasıyla açılır.

### Derleme

`MyCity` klasörünü Android Studio'da açıp emülatörde ya da cihazda çalıştırabilirsiniz (min SDK 23).

```bash
cd MyCity
./gradlew assembleDebug
```

Projenin arka planı için: [docs/project-proposal.md](docs/project-proposal.md).

### Geliştirilebilecekler

- `ListView` yerine `ViewHolder` ile `RecyclerView` kullanmak
- Şehri statik bir alan yerine `Intent` ile id üzerinden aktarmak
- Şehir verilerini koddan değil bir JSON asset'inden yüklemek
