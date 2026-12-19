# MyCity

An Android app that lists Turkey's provinces and opens a detail page with the city's photo, licence plate code and a short description. Built in Java as my graduation project.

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
