# Publicar `rutas.json` como API (GitHub Pages)

La app de la PR4 descargará este fichero por HTTPS. Basta con alojarlo en GitHub Pages
(gratis, sin servidor que mantener).

1. En GitHub, crea un repositorio público, por ejemplo `rutas-granada-api`.
2. Sube `rutas.json` a la raíz (**Add file › Upload files**).
3. **Settings › Pages › Build and deployment**: *Source* «Deploy from a branch»,
   rama `main`, carpeta `/ (root)` › **Save**.
4. En uno o dos minutos estará en:

```
https://TU_USUARIO.github.io/rutas-granada-api/rutas.json
```

Ábrelo en el navegador para comprobarlo y apunta esa URL . En Retrofit:

```kotlin
Retrofit.Builder()
    .baseUrl("https://TU_USUARIO.github.io/rutas-granada-api/")   // termina en "/"
    // …convertidor JSON…
    .build()

interface RutasApi {
    @GET("rutas.json")
    suspend fun rutas(): RespuestaRutas
}
```

## Ideas para clase

* **Añadir rutas durante la práctica:** edita el JSON en GitHub y, al pulsar «Actualizar» en la
  app, aparecen las nuevas. Así se ve que los datos vienen de la red.
* **Probar errores:** cambia la URL por una que no exista (error 404) o activa el modo avión para
  que el alumnado programe los mensajes de error.

