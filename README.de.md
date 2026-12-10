[English](README.md) | **Deutsch**

# MuzicStream-Quelle „YouTube Music“

Eine YouTube-Music-Quelle für [MuzicStream](https://github.com/eierman324/MuzicStream): Suche, Startseite, Alben, Künstler, Playlists, Radio, Suchvorschläge und Abgleich (`lookup`), die Audio-URLs kommen **direkt aus der Player-API von YouTube**. Kein yt-dlp, Python oder bgutil zu installieren. Der ganze Code steht in [`youtube.rs`](youtube.rs).

**Nur zum privaten Selbsthosten gedacht.** Die Nutzung von YouTube-Inhalten über fremde Clients kann gegen die Nutzungsbedingungen von YouTube verstoßen. Wer diese Quelle betreibt, ist selbst dafür verantwortlich, diese Bedingungen einzuhalten, und tut das auf eigenes Risiko.

## Wie sie an das Audio kommt

Die Quelle fragt `youtubei/v1/player` als visionOS-, Android-VR- und TV-Embed-Client. Diese bekommen unverschlüsselte Audio-URLs ohne PO-Token. Bevor eine URL benutzt wird, prüft die Quelle, ob googlevideo sie wirklich ausliefert, und probiert sonst den nächsten Client. Der Ansatz ist aus [Riff](https://github.com/rootscripts/riff) übernommen (MIT, siehe [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)).

Das funktioniert nur, solange YouTube diese Clients akzeptiert.

YouTube bindet Stream-URLs an die IP, die sie angefragt hat, und lehnt Rechenzentrums-IPs oft ab. Deshalb wird das Audio durch diese Quelle geleitet, und sie läuft am besten an einem normalen Heim-Internetanschluss (etwa 130 kbit/s pro Hörer). Als Cloudflare Worker läuft sie nicht.

## Bauen und starten

Braucht [Rust](https://rustup.rs).

```bash
cargo run --release   # lauscht auf Port 8081
```

Dann einen HTTPS-Reverse-Proxy davorsetzen und die Adresse in MuzicStream unter „Quellen“ hinzufügen.

Tests: `cargo test`.

## Einstellungen

Als Umgebungsvariablen, alle optional:

| Variable | Bedeutung |
|---|---|
| `SOURCE_NAME` | Anzeigename (Standard: „YouTube Music“) |
| `SOURCE_SHORT` | Kurzname für das Abzeichen in Songlisten, max. 6 Zeichen (Standard: „YTM“) |
| `SOURCE_CONTACT` | Link zu Impressum/Kontakt des Betreibers |
| `SOURCE_PASSWORD` | Passwort für die Quelle (leer = offen) |
| `SIGNING_SECRET` | Fester Schlüssel für signierte Audio-Links (sonst bei jedem Start ein neuer) |
| `PUBLIC_URL` | Öffentliche Adresse, falls die Proxy-Header nicht stimmen |
| `PORT` | Port (Standard: 8081) |

## Diagnose

`/health` zeigt Laufzeit und Stream-Statistik, darunter welcher Client die letzte URL geliefert hat (`lastClient`) und den letzten Fehler.

## Gemeinsamer Code

Alles nach der Zeile `// ==== SHARED ====` in `youtube.rs` ist eine Kopie des Codes, den alle Quellen in [MuzicStream](https://github.com/eierman324/MuzicStream) (`sources/commons`) teilen. Nicht hier ändern, sondern von dort aktualisieren.
