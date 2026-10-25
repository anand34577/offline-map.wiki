# Android integration

Pick what fits your app. The library is in `android/offlinemap`; build it with `cd android && ./gradlew :offlinemap:assembleRelease` and add the `.aar` to your app.

## 1. Simplest: raster tiles from the server
Any library that takes an OSM tile URL works. See [[Tile-URLs-and-Integration]] (osmdroid example).

## 2. Native vector map, with the server on your LAN
```kotlin
OfflineMap.applyServer(map, "http://192.168.1.10:8080", theme = "dark")
val places = ServerGeocoder("http://192.168.1.10:8080").search("hospital", lat, lon, 10)
val route  = ServerRouter("http://192.168.1.10:8080").route(listOf(19.07 to 72.87, 19.10 to 72.89), TravelMode.CAR)
```

## 3. Fully on the phone, no server at all
Copy the `.mbtiles` file to the phone, then:
```kotlin
OfflineMap.applyLocal(map, context, File(context.getExternalFilesDir(null), "india.mbtiles"), theme = "light")
```
For offline search on the phone: `offlinemap export-android -search-out app/src/main/assets/search.db -mbtiles india.mbtiles`.

## 4. WebView, no native map library
```kotlin
val web = OfflineMapWebView(webView, "http://192.168.1.10:8080") { event -> /* click, moveend ... */ }
web.addMarker("site", 19.076, 72.877, label = "Site A")
web.showRoute(listOf(19.07 to 72.87, 19.10 to 72.89), TravelMode.CAR)
```

Allow plain `http://` to your server in the app (`android:usesCleartextTraffic="true"` or a network security config), because LAN servers rarely have certificates.
