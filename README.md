# ⚔️ Combat Music Mod — Minecraft 1.20.1 Forge

Reproduce música personalizada (MP3/WAV/OGG) automáticamente cuando entras en combate. Totalmente configurable desde el menú del juego.

---

## 📦 Requisitos

| Requisito | Versión |
|-----------|---------|
| Minecraft | 1.20.1  |
| Forge     | 47.2.0+ |
| Java      | 17+     |

---

## 🔨 Cómo compilar el mod

### Requisitos previos
- JDK 17 instalado
- Conexión a internet (para descargar dependencias de Gradle)

### Pasos

1. Descarga o clona este proyecto.
2. Abre una terminal en la carpeta raíz (`combatmusic/`).
3. Ejecuta:

```bash
# En Windows
gradlew.bat build

# En Linux/Mac
./gradlew build
```

4. El archivo `.jar` compilado estará en:
   ```
   build/libs/combatmusic-1.0.0.jar
   ```

---

## 🚀 Instalación

1. Instala **Minecraft Forge 1.20.1** desde [https://files.minecraftforge.net](https://files.minecraftforge.net)
2. Copia el archivo `combatmusic-1.0.0.jar` a la carpeta `mods/` de tu instalación de Minecraft.
3. ¡Listo! Inicia Minecraft con el perfil de Forge.

---

## ⚙️ Cómo configurar tu música de combate

### Desde el menú de mods (recomendado)
1. En el menú principal, ve a **Mods** → busca **Combat Music** → pulsa **Config**
2. O desde dentro del juego: **ESC** → **Mods** → **Combat Music** → **Config**

### En la pantalla de configuración verás:

| Opción | Descripción |
|--------|-------------|
| **+ Añadir MP3** | Abre el explorador de archivos de tu PC para seleccionar canciones |
| **✕ Eliminar** | Elimina la pista seleccionada de la lista |
| **Limpiar Todo** | Vacía toda la lista de pistas |
| **▲ / ▼** | Reordena las pistas manualmente |
| **Orden aleatorio** | Si está marcado, las pistas se reproducen en orden aleatorio |
| **Volumen** | Volumen de la música (0.0 = mudo, 1.0 = máximo) |
| **Seg. sin combate** | Segundos sin recibir/dar golpes antes de que la música pare (5-60) |

### Formatos de audio soportados
- ✅ **WAV** — Mejor compatibilidad (recomendado)
- ✅ **OGG** — Soportado
- ✅ **MP3** — Soportado (requiere que Java tenga soporte MP3, normalmente incluido)

> 💡 **Consejo:** Si un MP3 no suena, conviértelo a WAV con [Audacity](https://www.audacityteam.org/) (gratis). Es 100% compatible.

---

## 🎵 Cómo funciona

1. Cuando golpeas a un mob/jugador **o** te golpean a ti, se activa la música de combate.
2. La música se reproduce en **bucle** — cuando termina una pista, pasa a la siguiente.
3. Si pasan N segundos sin combate (configurable), la música se detiene gradualmente.
4. Puedes elegir entre **orden secuencial** (en el orden que pusiste) o **aleatorio**.

---

## 📁 Dónde se guarda la configuración

El archivo de configuración se guarda automáticamente en:
```
.minecraft/config/combatmusic-client.toml
```

Puedes editarlo manualmente si lo deseas:
```toml
[client]
    enableMod = true
    musicTracks = ["C:/Musica/batalla1.mp3", "C:/Musica/batalla2.wav"]
    randomOrder = false
    combatTimeout = 8
    volume = 0.8
```

---

## ❓ Preguntas frecuentes

**¿El mod funciona en servidores?**
Sí, es 100% client-side. No necesitas instalarlo en el servidor.

**¿Por qué no suena mi MP3?**
Java tiene soporte MP3 limitado según la JVM. Convierte el archivo a WAV con Audacity.

**¿Puedo usar este mod con otros mods de música?**
Sí, pero puede haber conflictos de audio. Se recomienda desactivar la música de Minecraft en Opciones → Música para evitar superposición.

**¿El mod pausa el juego?**
No. La pantalla de configuración NO pausa Minecraft (`isPauseScreen = false`).

---

## 📜 Licencia

MIT — Libre para usar, modificar y distribuir.
