# Arvutite Parandamine

Arvutite diagnostika ja parandamine koos sõbraga — nii koolis vabatahtliku IT-toena kui ka isiklikult vanade arvutite taastamisel.

## Mida tegime

Aitasime õpetajatel ja kaasõpilastel lahendada igapäevaseid arvutiprobleeme koolis. Lisaks taastasime ja uuendasime vanemaid arvuteid — puhastasime riistvara, vahetasime komponente ja installirisime operatsioonisüsteeme uuesti.

## Levinumad probleemid ja lahendused

### Tarkvara

| Probleem | Lahendus |
|----------|----------|
| Windows aeglane / hangub | Startup programmide keelamine, temp failide puhastamine |
| Viirus / reklaamvara | Malwarebytes skannimine, kahtlaste programmide eemaldamine |
| Windows ei käivitu | Startup Repair, System Restore |
| Draiver puudu | Device Manager, tootja veebilehelt õige draiver |
| Ketas täis | WinDirStat analüüs, mittevajalike failide kustutamine |

### Riistvara

| Probleem | Lahendus |
|----------|----------|
| Arvuti ei käivitu | Toitekaabli kontroll, RAM mooduli re-installimine |
| Ülekuumenemine | Ventilaatori puhastamine, termopasta vahetus |
| Monitor ei tule tööle | Kaabli kontroll, Display Settings reset |
| Klaviatuur / hiir ei tööta | USB port vahetus, draiveri uuendus |
| Internet ei tööta | IP uuendus (`ipconfig /release` + `/renew`), DNS muutmine |

## Diagnostika tööriistad

```
# Windows diagnostika käsud
ipconfig /all          - võrgu info
ping 8.8.8.8           - interneti ühendus
sfc /scannow           - süsteemifailide kontroll
chkdsk C: /f           - ketta kontroll
msconfig               - startup programmid
eventvwr               - event log vead
```

**Programmid:**
- CrystalDiskInfo — ketta tervise kontroll
- HWiNFO — riistvara temperatuurid ja info
- Malwarebytes — pahavara eemaldamine
- Recuva — kustutatud failide taastamine

## Õpitud

- Süsteemne lähenemine probleemide lahendamisele
- Windows diagnostika käsud ja tööriistad
- Riistvara ja tarkvara tõrkeotsing
- Kasutajatele tehniliste lahenduste selgitamine
- Erinevate arvutimudelite riistvara tundmine
