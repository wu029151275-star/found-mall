# Found — Find Any Store in a Mega Mall

**在大型商場找不到店？拍照認店面，跟著地標走。** Found 是一個開源專案：你拍下眼前任何一家店的招牌，系統判斷你在哪裡，再用「看到 X 店右轉、直走約 200 米」這種地標路線帶你到目的地。不靠室內 GPS，不用下載 App。第一個商場是曼谷 centralwOrld（789 家店）。拍照核對店面的人有酬勞（以 USDT 支付），專案基金由創辦人先放入 1,000 USDT，也接受公開捐款，錢放在鏈上多簽錢包，任何人可查。

> **Status (30 December 2026): early prototype.** The finder described below runs as a private prototype, and its code is not in this repo yet. What you will find here today: the project rules, the data format and the [Thai sign-up page](https://wu029151275-star.github.io/found-mall/) for the first photo task.

---

## The story

On 30 December 2026, the founder was in centralwOrld, Bangkok — one of the largest malls in Asia — looking for Birkenstock. The mall directory said "1F, Eden Zone". Staff in other shops didn't know, and pointed the wrong way. Indoor GPS doesn't work. Unit numbers like "E102" are printed nowhere on the actual storefronts. It took almost an hour of walking in circles to find the store.

Every mega mall in the world has this problem. Official directories list stores but can't tell you how to walk there. Google Maps stops at the door.

**Found** fixes it the way humans actually navigate: landmarks.

1. **Snap a photo** of any storefront in front of you. We recognize the sign and know where you're standing.
2. **Follow landmark directions**: "Pass CALVIN KLEIN, keep straight ~20 m → turn right at MLB → straight ~200 m → you're there." Each step shows the storefront photo you'll see.
3. **Escalators are landmarks too.** Malls have a dozen escalators; "go to 2F" is useless. Found anchors every floor change: "Take the escalator next to DIVANA GLOBAL up to 2F — you come out facing LET'S RELAX."

No app to download: the finder is a web page. Search the store, then walk.

## First mall: centralwOrld, Bangkok

What the prototype covers:

- 789 stores, 11 floors (B2, B1 and 1–9), 9 zones, 1,084 units — seeded from the mall's [official directory](https://www.centralworld.co.th/en/directory)
- 18 interface languages (auto-detected, remembered)
- Photo recognition of storefront signs, matched back to the directory
- Landmark route cards with storefront photos and turn icons
- Vertical anchors for escalators/elevators (estimated from directory zones, pending community photo verification)
- Offline single-file HTML export — search stores with no network
- Downloadable mall model (JSON) and store list (CSV)

## How the money works

Maps rot. Stores move, close, rebrand. The only way this stays accurate is paying people on the ground to photograph and verify — so Found runs on a project fund that anyone can donate to and anyone can check.

**Seed fund: 1,000 USDT**, donated by the founder (Nate Ho) on 30 December 2026.

**Fund wallet (Safe multisig, BNB Smart Chain):**

```
0x02980aA8a2D1b81349C718C214CdfC685ca077AF
```

Verify the balance yourself: https://bscscan.com/address/0x02980aA8a2D1b81349C718C214CdfC685ca077AF

Every donation in, every payout out, is on-chain and public. The leaderboard is derived from the chain, not from a database anyone can edit.

### The split — written in stone

Every USDT donated is split:

| Share | Goes to |
|---|---|
| **60%** | Photo fund — paying contributors who photograph storefronts and anchors |
| **30%** | Verification & maintenance rewards — checking photos, fixing stale data |
| **10%** | Platform management fee — hosting, development, operations |

### Wallet migration rules

If the fund ever moves to a new wallet address:

1. Announced publicly in this repo **before** the move.
2. Old and new addresses both published, amounts verifiable on-chain to the last cent.
3. The announcement is **signed by the old wallet**, so anyone can verify it's really us.

We oppose secret moves, not moves. The multisig can also rotate signer keys without changing the address.

### Stop-loss principle

The 1,000 USDT seed is a ceiling, not a starting point. If the fund runs out and nobody donates, rewards pause. The founder does not auto-top-up. 1,000 USDT buys an answer — does anyone care? — not an obligation to fund this forever.

### No investment promises

Donations are donations. **We do not promise profit sharing, returns, or revenue to donors or anyone else.** Public fundraising with promised returns is securities issuance in most jurisdictions; we don't do that. What donors get is a name on the leaderboard, a mall that works, and a public ledger. Merchants buying exposure (below) are buying advertising, a normal commercial transaction.

## How to participate

### 📸 Photograph stores (paid)

Walk a mall, photograph storefronts, get paid from the project fund. **Open in Bangkok: centralwOrld (floors 1–7) and Siam Paragon (floors G, M, 1–5). About 10 baht (0.3 USDT) for each store that passes:**

- **10 stores close together:** about 100 baht (3 USDT). We pick the stores.
- **One full floor:** per store, at least about 500 baht (15 USDT).
- **All seven floors of the same mall:** per store, at least about 4,000 baht (120 USDT).

Each store is paid to one person only, first come first served.

**We pay in USDT, not in baht.** The USDT amounts are fixed; the baht figures use 1 USDT ≈ 34 baht (30 December 2026). You need a wallet that can receive USDT on BSC (BEP20).

Escalators, elevators (the skeleton of navigation) and toilets are part of each full floor.

**Sign up with the [form](https://form.typeform.com/to/FgD2uLU0).** Photos go into a Google Drive folder that we open for you, not into a chat. Please don't post your wallet address or contact details in Issues. The full steps and photo rules are on the [Thai page](https://wu029151275-star.github.io/found-mall/) and in [CONTRIBUTING.md](CONTRIBUTING.md).

### 🏬 Add a new mall, earn 5 USDT

Bring a mall that isn't in the system yet and claim a **5 USDT bounty**, first come first served. You must provide a verifiable directory source (official mall directory URL or equivalent) — no source, no claim, to prevent name-squatting. Claims are public with a pending-verification status; the bounty pays out after the mall model is built and verified.

### 🏆 Donate, get on the leaderboard

Donations (USDT on BSC, card coming) rank on a public leaderboard. The top donor is crowned that mall's **Guardian** — a banner shows how far ahead of #2 they are. Every entry shows "donate X more to pass the person above you." Yes, it's a game. It works for livestream tips; it can work for maps.

There's also an **earnings leaderboard**: top contributors by USDT earned, with name, photo, and wallet address. Identity is proven by wallet signature — you sign a message with your private key to bind your name and photo to your address. Earnings are on-chain, so the ranking can't be faked.

### 🛍️ Merchants: buy exposure

Stores can donate for exposure slots showing this month's events, offers, or exhibitions, clearly labelled "Sponsored":

- **50 USDT** — standard exposure slot
- **100 USDT** — featured slot (pinned, larger)

Your promotion also appears on the route card when someone navigates to your store. Merchant donations count toward the leaderboard and the 60/30/10 split. Promotions are uploaded by the merchant and auto-expire.

## Data format

Mall data is plain JSON — see [data/schema.md](data/schema.md) for the full spec:

- `stores` — name, floor, zone, aliases (including local-language names), sign photo
- `verticalAnchors` — each escalator/elevator with the landmark store beside it on each floor it serves
- Photo spec and anti-spam rules

Unit numbers exist in the data (from official directories) but are **never shown in the interface** — they're printed nowhere in real malls and are useless for navigation. Humans recognize signs, not codes.

## What's open source, what's not

In this repo now (AGPL-3.0): the project rules, the data format and the Thai sign-up page.

Planned for this repo under the same licence, not published yet: the finder interface and the leaderboard logic.

Not in this repo: the fund wallet keys (obviously), merchant admin backend, the production photo database, real donation records beyond what's on-chain.

This is the WordPress model: open code builds trust and lets anyone add their city's mall; the fund, the data, and the community are the moat. A closed, solo-maintained version of this dies in three months because nobody trusts the money. Open code is the entry ticket for anything involving other people's donations.

## Security model

- **Money lives on-chain**, in a multisig wallet. It is never on a server. If our database were hacked and edited, the chain exposes the discrepancy.
- **Store data and photos** live in cloud storage with versioning and backups.
- **User data is minimized**: wallet address, display name, photos. No passwords, no ID numbers, no card numbers (card payments, once added, will go through Stripe). The sign-up form asks for name, age and Gmail only. Nothing is collected in public Issues or comments.

## Roadmap

1. ✅ centralwOrld prototype (private for now), seed fund live on-chain
2. Photo task system + contributor payouts
3. New-mall bounty claims
4. Card donations
5. PWA (add to home screen, offline) — the finder stays web-first forever; an app only makes sense later for contributors who need push notifications

## License

AGPL-3.0. See [LICENSE](LICENSE). If you run a modified version as a network service, you must share your changes. That's deliberate: forks are welcome, closed clones harvesting the community's photos are not.

## 🇹🇭 สมัครถ่ายรูป (สำหรับทุกคนในกรุงเทพฯ)

รายละเอียดทั้งหมดอยู่ที่หน้านี้: **[wu029151275-star.github.io/found-mall](https://wu029151275-star.github.io/found-mall/)**

เลือกได้ 2 ห้าง: centralwOrld (ชั้น 1–7) และ Siam Paragon (ชั้น G, M, 1–5) ค่าตอบแทนเท่ากัน

1. กรอก[แบบฟอร์ม](https://form.typeform.com/to/FgD2uLU0) เลือกห้าง แล้วเลือก 10 ร้าน ทั้งชั้น หรือครบ 7 ชั้น ต้องมี Gmail
2. รออีเมลยืนยันก่อน แล้วค่อยเริ่มถ่าย ในอีเมลมีลิงก์โฟลเดอร์ Google Drive ส่วนตัวของคุณ ถ้าเลือก 10 ร้าน จะมีรายชื่อร้านด้วย (ร้านเดียวกันจ่ายให้คนเดียว มาก่อนได้ก่อน)
3. ถ่ายรูปและอัปโหลดเข้าโฟลเดอร์นั้นภายใน 7 วัน คนสมัครคนอื่นไม่เห็นรูปของคุณ
4. เราตรวจรูป ถ้ายังไม่ครบ เราจะส่งรายชื่อร้านที่ขาดไปทางอีเมล
5. ตรวจผ่านแล้ว เราจะอีเมลขอที่อยู่กระเป๋า USDT เครือข่าย BSC (BEP20) แล้วโอนเงินให้

คิดตามจำนวนร้านที่ผ่าน ร้านละประมาณ 10 บาท (รับเป็น 0.3 USDT)

- 10 ร้าน = ประมาณ 100 บาท (3 USDT)
- ทั้งชั้น = ขั้นต่ำประมาณ 500 บาท (15 USDT)
- ครบ 7 ชั้นของห้างเดียวกัน = ขั้นต่ำประมาณ 4,000 บาท (120 USDT)

**เราจ่ายเป็น USDT เท่านั้น ไม่ใช่เงินบาทเข้าบัญชีธนาคาร** ต้องมีกระเป๋าที่รับ USDT บนเครือข่าย BSC (BEP20) ได้

**ไม่ต้องส่งรูปทางแชต อัปโหลดเข้าโฟลเดอร์อย่างเดียว และอย่าโพสต์ที่อยู่กระเป๋าหรือข้อมูลติดต่อใน Issues หรือในคอมเมนต์**
