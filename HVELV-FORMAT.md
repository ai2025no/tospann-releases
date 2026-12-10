# Tospann ↔ Hvelv: filformat

Tospann kan sende økonomien til Hvelv og hente kjøp fra Hvelv. Begge veier bruker en JSON-fil.
Finnes i appen under **Mer → Budsjett og Hvelv** (eller Hjemme → Penger → Budsjett).

## Fra Tospann til Hvelv (`tospann-til-hvelv-ÅÅÅÅ-MM-DD.json`)

```json
{
  "format": "tospann-okonomi",
  "versjon": 1,
  "valuta": "NOK",
  "husstand": [{"id": "a", "navn": "Ken"}, {"id": "b", "navn": "…"}],
  "utgifter":  [{"id": "tospann_…", "dato": "2026-12-11", "belop": 389.5, "tekst": "Rema 1000", "kategori": "mat", "betaltAv": "Ken", "andel": {"Ken": 0.5, "…": 0.5}, "tur": null}],
  "regninger": [{"id": "tospann_…", "navn": "Strøm", "belop": 1200, "forfallsdag": 20, "hvem": ["Ken"]}],
  "sparemal":  [{"id": "tospann_…", "navn": "Gran Canaria", "mal": 18000, "frist": "2027-01-12", "spart": 4000}],
  "budsjett":  [{"kategori": "mat", "navn": "Mat og dagligvarer", "grense": 7000}],
  "turer":     [{"id": "tospann_…", "navn": "Gran Canaria", "fra": "2027-01-12", "til": "2027-01-19", "budsjett": 18000, "brukt": 450}]
}
```

Kategorier: `mat`, `ute`, `hjem`, `barn`, `transport`, `reise`, `fritid`, `annet`.

## Fra Hvelv til Tospann

Tospann leser en liste under `transaksjoner` (eller `transactions`, `utgifter`, `expenses`):

```json
{ "transaksjoner": [ {"id": "hv-123", "dato": "2026-12-11", "belop": -389.5, "tekst": "Rema 1000", "kategori": "mat"} ] }
```

- `belop` kan være negativt eller positivt; Tospann bruker beløpet uten fortegn.
- Rader med `"type": "inntekt"` / `"income"` hoppes over.
- `id` brukes til å unngå duplikater; samme fil kan hentes flere ganger.
- Rader med id som starter på `tospann_` hoppes over (de kom fra Tospann).
- Importerte kjøp regnes som personlige (påvirker ikke hvem som skylder hvem).
