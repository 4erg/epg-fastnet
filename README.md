# Guía EPG para Fastnet

Archivo XMLTV con la programación de 96 canales del servicio Fastnet, generado cada 6 horas por GitHub Actions con [iptv-org/epg](https://github.com/iptv-org/epg).

URL para el panel:

```
https://raw.githubusercontent.com/4erg/epg-fastnet/main/guia.xml
```

Fuentes: tv.movistar.com.pe, mi.tv (Perú) y programacion.tcc.com.uy (HBO, Discovery Turbo/Theater/World, E!, Food Network y Kanal D).

Para agregar un canal, añade una línea en `channels.xml` y ejecuta la acción "Guia EPG" desde la pestaña Actions. Si la guía sale con menos de 2000 programas, se conserva la anterior.
