# Contributing to Found

There are four ways to contribute. Two of them pay.

## 1. Photograph stores (paid)

The photo fund pays contributors in USDT (BSC) for verified storefront and anchor photos.

**Before you shoot:**

- Check the mall's task list — stores without photos and unverified anchors pay; duplicates don't.
- Anchor photos (escalator/elevator exits + the landmark store beside them) pay a premium. They're the skeleton of every cross-floor route.
- Task bundles (one full floor, all anchors in a zone, first photos of new stores) pay better than single shots.

**Photo requirements** (full spec in [data/schema.md](data/schema.md)):

- Sign clearly readable, shot front-on, surroundings visible
- Your own photo — no Google Maps screenshots, no other people's images, no AI images
- Location must match the directory (floor/zone); neighbours in frame must make sense

**Getting paid:**

1. Submit photos with the store id and your wallet address (BSC).
2. A verifier checks against the anti-spam rules (duplicate / unreadable / location mismatch / not yours / farming).
3. Approved rewards accumulate; withdraw to your wallet. Payouts are on-chain and public.
4. To appear on the earnings leaderboard with your name and photo, sign a message with your wallet to prove the address is yours.

Farming (bulk junk, recycled photos) forfeits pending rewards and gets the wallet banned.

## 2. Verify submissions (paid)

The verification pool (30% of donations) pays reviewers who check photo submissions and stale data: Is the sign readable? Does the location match? Has this store closed or moved? Consistent, accurate reviewers get more tasks.

## 3. Add a new mall (5 USDT bounty)

1. Open an issue titled `New mall: <name>, <city>` with:
   - Official directory source URL (required — no source, no claim; this prevents name-squatting)
   - Approximate store count and floors
   - Your BSC wallet address
2. First valid claim wins; the public claim list shows pending-verification status.
3. We build the mall model from the directory; you help verify anchors and first photos on site.
4. Bounty pays after the model is built and verified.

## 4. Code and data (volunteer, AGPL-3.0)

- Fork, branch, pull request. Keep changes focused.
- Data fixes (wrong floor, closed store, missing alias) are as welcome as code — include your source or photo evidence.
- Interface text must be honest about estimates: estimated anchors and distances are labelled, never presented as measured fact. Unit numbers never appear in the UI.
- No fake reviews, no invented store data, no AI-generated storefront images.

## Donations and merchants

- Donate USDT (BSC) to the fund wallet in the README; the leaderboard updates from chain data. Donations are gifts — no profit sharing or returns are promised to anyone.
- Merchants: exposure slots are 50 USDT (standard) / 100 USDT (featured), labelled "Sponsored", uploaded by you, auto-expiring. Open an issue titled `Merchant exposure: <store>, <mall>`.

## Rules of the house

- The fund split (60% photo / 30% verification / 10% platform) and wallet migration rules in the README are commitments, not suggestions. Proposals to change them need public discussion in issues first.
- If the fund empties and donations stop, rewards pause. Nobody is owed a top-up.
- Be decent. This is a map for lost people, maintained by people who walk malls with cameras.
