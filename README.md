# Guía de deportes para Fastnet

Archivo XMLTV con la programación de 12 canales deportivos de Perú, generado cada 6 horas por GitHub Actions con [iptv-org/epg](https://github.com/iptv-org/epg).

URL para el panel:

```
https://raw.githubusercontent.com/4erg/epg-fastnet/main/deportes.xml
```

Canales: ESPN 1 al 7, Movistar Deportes, Liga 1, Liga 1 MAX y PX Sports (fuente: tv.movistar.com.pe), y TyC Sports (fuente: mi.tv).

Para agregar un canal, añade una línea en `channels.xml` y ejecuta la acción "Guia de deportes" desde la pestaña Actions.
