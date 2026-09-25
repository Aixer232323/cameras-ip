# Cameras IP

Projecte per a la gestió/visualització de càmeres IP.

## Estructura

- `src/` — codi font
- `docs/` — documentació

## Escaneig de xarxa

El projecte inclou una eina per detectar càmeres IP i altres dispositius connectats a la xarxa local.

```
npm run scan
```

o directament:

```
node src/scan.js
```

### Què fa

1. **Detecta la xarxa local** a partir de la interfície IPv4 activa de l'equip.
2. **Cerca càmeres ONVIF** mitjançant WS-Discovery (multicast UDP a `239.255.255.250:3702`) — els dispositius compatibles amb ONVIF responen directament i queden marcats com `[ONVIF]`.
3. **Escaneja tota la subxarxa** (`.1`–`.254`) buscant ports habituals de càmeres IP i DVRs/NVRs: `80`, `443`, `554` (RTSP), `8000`, `8080`, `37777`, `34567`, `2020`, `8899`, `9000`.
4. **Identifica el fabricant de cada dispositiu per MAC**: llegeix la taula ARP local (`arp -a`) per obtenir la MAC de cada IP trobada i consulta el fabricant (OUI) a través de l'API pública [macvendors.com](https://macvendors.com). Això permet distingir, per exemple, una càmera d'un fabricant conegut (Hikvision, Dahua, etc.) d'un router o un altre dispositiu de la xarxa.
5. **Consulta informació del dispositiu ONVIF** (`GetDeviceInformation`): per a cada càmera trobada per ONVIF, es consulta el fabricant, model, versió de firmware i número de sèrie directament al dispositiu, fent servir la `XAddr` (URL del servei ONVIF) retornada pel propi WS-Discovery. Alguns dispositius permeten aquesta consulta sense autenticar-se; altres requereixen credencials.

### Credencials ONVIF

Si la càmera requereix autenticació per a `GetDeviceInformation`, passa l'usuari i la contrasenya per variables d'entorn (recomanat, per no deixar-les a l'historial de la terminal):

```
$env:ONVIF_USER = "admin"
$env:ONVIF_PASS = "la-teva-contrasenya"
node src/scan.js
```

o directament per paràmetre:

```
node src/scan.js --user admin --pass la-teva-contrasenya
```

Les credencials només s'envien al dispositiu ONVIF corresponent (autenticació WS-Security amb digest, no en text pla). Mai es guarden ni es pugen al repositori.

### Sortida

Per cada dispositiu trobat es mostra la IP, els ports oberts, la MAC, el fabricant identificat i si s'ha confirmat com a càmera ONVIF:

```
192.168.0.23  ->  ports: 80, 554, 8899  |  68-B9-D3-0A-6A-D2 (Shenzhen Trolink Technology CO, LTD)  [ONVIF]
```

> Nota: la identificació de fabricant envia la MAC de cada dispositiu trobat a un servei extern (api.macvendors.com) per resoldre'n l'OUI.

## Visualització web dels streams

El projecte inclou un servidor web que mostra en directe les càmeres ONVIF trobades a la xarxa.

Requereix **ffmpeg** instal·lat i disponible al `PATH` (fa la conversió RTSP → MJPEG).

```
npm run web
```

o directament:

```
node src/server.js
```

Després obre **http://localhost:3000** al navegador. La pàgina detecta automàticament les càmeres ONVIF de la xarxa i mostra una graella amb la imatge en directe de cadascuna (MJPEG, sense àudio, uns 1–2 segons de latència).

Si les càmeres requereixen autenticació (habitual per obtenir la URL RTSP mitjançant el servei de mitjans ONVIF), passa les credencials igual que amb l'escaneig:

```
$env:ONVIF_USER = "admin"
$env:ONVIF_PASS = "la-teva-contrasenya"
node src/server.js
```

El port per defecte és `3000` (configurable amb la variable `PORT`).

### Càmeres que no responen a WS-Discovery

Algunes càmeres (per exemple la `192.168.0.18`) no responen al WS-Discovery multicast tot i tenir servei ONVIF actiu en un port conegut. Per afegir-les manualment a la graella, passa la variable `EXTRA_CAMERAS` amb parelles `ip=xaddr` separades per comes:

```
$env:EXTRA_CAMERAS = "192.168.0.18=http://192.168.0.18:8899/onvif/device_service"
node src/server.js
```

### Com funciona

1. El navegador demana `/api/cameras`, que fa WS-Discovery + `GetDeviceInformation` per llistar les càmeres (fabricant, model...).
2. Cada targeta de la graella carrega `/stream/<ip>`, que al servidor:
   - obté la URL RTSP real de la càmera via ONVIF (`GetCapabilities` → `GetProfiles` → `GetStreamUri`),
   - hi afegeix les credencials si s'han proporcionat,
   - llança `ffmpeg` per transcodificar el RTSP a MJPEG i el retransmet directament com a resposta HTTP (`multipart/x-mixed-replace`), que el navegador mostra amb una simple etiqueta `<img>`.

## Inventari de càmeres conegudes

Càmeres detectades a la xarxa local (`192.168.0.0/24`) fins ara:

| IP | Fabricant / Model | MAC | ONVIF | Notes |
|---|---|---|---|---|
| 192.168.0.23 | WVC W5M (fw `07.26100.07.25`, s/n `WVCA7TWMCOCBRFFY`) | 68-B9-D3-0A-6A-D2 | Sí | Confirmada per WS-Discovery; servei ONVIF a `:8899`. Info de dispositiu obtinguda sense credencials. Ports oberts: 80, 554, 8899. |
| 192.168.0.18 | WVC W5M (fw `07.26100.07.25`, s/n `WVCA7TTPKTIPXHLS`) | 68-B9-D3-0C-3A-A2 | Sí | Confirmada manualment via `GetDeviceInformation` amb credencials (mateix usuari/contrasenya que la .23); servei ONVIF a `:8899`. No respon a WS-Discovery ni el port 8899 surt com a obert a l'escaneig de ports — cal consultar-la directament. Ports oberts detectats: 80, 554 (RTSP). |
| 192.168.0.14 | FN-LINK Technology — **no és una càmera**: impressora 3D Elegoo (mòdul WiFi FN-LINK integrat) | 80-9D-65-41-03-AA | No | Port obert: 80 (interfície web Elegoo). Provat `/onvif/device_service` i `/onvif/services`: respon 200 amb la pàgina web normal, no dades ONVIF. |
| 192.168.0.1 | Sercomm Corporation (probablement el router) | 78-81-02-B5-7A-06 | No | Ports oberts: 80, 443. |

> Aquesta taula és una referència manual de l'estat de la xarxa en un moment donat (última actualització: escaneig del 2026-09-25). Per obtenir l'estat actual, executa `npm run scan`.

## Estat

Escaneig, identificació de dispositius i visualització web dels streams implementats.
