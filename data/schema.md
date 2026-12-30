# Mall Data Schema

One JSON file per mall. The format is deliberately boring: plain JSON, no database required, so anyone can add their city's mall with a text editor and a pull request.

## Top-level structure

```json
{
  "mall": {
    "id": "centralworld",
    "name": "centralwOrld",
    "city": "Bangkok",
    "country": "TH",
    "languages": ["th", "en"],
    "source": "https://www.centralworld.co.th/en/directory",
    "updatedAt": "2026-12-30"
  },
  "floors": ["B2", "B1", "1F", "2F", "3F", "4F", "5F", "6F", "7F", "8F", "9F"],
  "zones": ["Eden", "Central Court", "Beacon", "Atrium", "Forum", "Groove", "Hug Thai", "Isetan", "Zen"],
  "stores": [],
  "verticalAnchors": []
}
```

## stores[]

```json
{
  "id": "birkenstock-eden-1f",
  "name": "Birkenstock",
  "aliases": ["勃肯", "เบอร์เคนสต็อก"],
  "floor": "1F",
  "zone": "Eden",
  "units": ["E102", "E103"],
  "category": "shoes",
  "signPhoto": "photos/birkenstock-eden-1f.jpg",
  "status": "open",
  "verifiedAt": "2026-12-30",
  "verifiedBy": "contributor-001"
}
```

Field rules:

- `id` — stable slug, unique within the mall. Never reuse an id for a different store.
- `name` — as written on the sign.
- `aliases` — search terms in other languages/scripts (e.g. Chinese, Thai). This is how a Taiwanese tourist typing 勃肯 finds Birkenstock.
- `floor` / `zone` — must match values in the top-level lists.
- `units` — official unit numbers if known. **Data only; never displayed in the interface.** Real malls don't print them on storefronts.
- `signPhoto` — path to the storefront photo, or `null` if none yet (UI falls back to a brand-name card; never a fake/AI image).
- `status` — `open`, `closed`, `moved`, `unverified`.
- `verifiedAt` / `verifiedBy` — last on-site verification date and a contributor id. Never put a wallet address or contact detail here.

Multi-floor stores (e.g. Zara on 2F and 6F) get one entry per floor, linked by a shared `brandId`, with a `floorNote` if known what each floor sells. If unknown, say unknown — never invent.

## verticalAnchors[]

The skeleton of navigation. Every escalator/elevator bank that connects floors, anchored to the landmark store beside it on **each** floor.

```json
{
  "id": "esc-eden-1f-2f-a",
  "type": "escalator",
  "landmarks": {
    "1F": "divana-global-1f",
    "2F": "lets-relax-2f"
  },
  "direction": "both",
  "status": "estimated",
  "verifiedAt": null,
  "verifiedBy": null
}
```

Field rules:

- `landmarks` — floor → store id beside the escalator/elevator exit on that floor. This is what directions use: "Take the escalator next to DIVANA GLOBAL up to 2F — you come out facing LET'S RELAX."
- `status` — `estimated` (inferred from directory zones, not yet checked on site) or `verified` (photographed on site). Estimated anchors must be labelled as such in the UI. When no anchor can be estimated, the UI must say "take a photo so we can locate you" instead of guessing.
- Anchor photos are part of every floor bundle: without anchors, cross-floor routes are fiction.

## Photo spec

The rules for photographers are in [CONTRIBUTING.md](../CONTRIBUTING.md#1-photograph-stores-paid). In short:

- Two photos per store: the whole sign, front-on and readable; and the store with its neighbours in the same frame.
- The floor map, or the floor sign if there is no map.
- Every escalator and elevator: the elevator door with its number, or the escalator end with its floor label, plus four photos turning around from the same spot. Every toilet, from the corridor outside.
- Stores that are open but missing from the official directory count too.
- Original phone files (JPEG or HEIC, long edge ≥ 1200 px, 10 MB or less), no editing, no screenshots.
- Contributor must own the photo. Google Maps / Street View images and other people's photos are **not accepted** — licensing and caching terms prohibit building a database from them. The whole point of the photo fund is buying clean rights.

## Anti-spam rules

Rewards are denied when:

1. **Duplicate** — the same store is sent twice, or it already has a verified photo and nothing changed. (Re-verification after a store moves/rebrands does pay.)
2. **Unreadable sign** — brand name not legible in the photo.
3. **Location mismatch** — photo doesn't match the directory floor/zone, or neighbours in frame contradict the claimed position.
4. **Not your photo** — reverse-image matches, screenshots, AI-generated images.
5. **Farming** — bulk low-effort submissions, same photo resubmitted with crops/filters.

Verification rewards (the 30% pool) pay reviewers who check submissions against these rules. A contributor caught farming loses pending rewards; repeat offenders are banned by wallet address.

## Route model

Routes are generated from corridor order within a zone/floor plus vertical anchors — an estimate, labelled as such, not official indoor navigation. Distances are approximate ("~20 m", "~200 m"). As verified photos and anchors accumulate, estimates get replaced by measured reality. Honesty about what's estimated is a feature: one fake "10 m total" destroys trust in every other direction.
