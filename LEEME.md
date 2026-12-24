# Duel Client (Fabric, Minecraft Java 1.21.11)

**Estado: codigo sin compilar ni probar.**

## Compilar
1. Instalar JDK 21 y Gradle (una version reciente, compatible con Loom 1.19).
2. En esta carpeta: `gradle build`
3. Copiar `build/libs/duelclient-0.1.0.jar` a `.minecraft/mods`, junto con Fabric API, con Fabric Loader instalado.

Si falla, copiar el primer error completo y mandarlo al chat.

## Donde funciona
En un mundo propio o LAN que hosteas, funciona directo.
Para otro server (o si entras a la LAN de tu amigo): abrir `.minecraft/config/duelclient.json`
con el juego cerrado y anotar la IP tal como la pones en el juego:

    "servers": ["192.168.0.10:25565"]

## Uso
Shift derecho abre y cierra. Click izquierdo activa, click derecho muestra opciones.

## Limites
- No incluye Tracers todavia.
- No hay evasion de anticheat: un server con anticheat o Paper puede rechazar Speed, Anti Knockback o Scaffold.
- Los modulos no apuntan la camara; Scaffold y Surround pueden fallar en servers estrictos.
