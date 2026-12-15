# RFC-001 — Independent games ecosystem and platform boundary

Status: Proposed for engineering review.

## Context
Labor City has evolved from a pixel-art city simulation concept to a hub for independent games and creators. Genesis is a static public site, with Numora as the first playable web prototype.

## Proposal
Keep the platform engine agnostic. Separate game code and release lifecycles from the portal. Retain the previous city renderer and assets for possible reuse; no forced history rewrites. Start with static hosting, catalog and editorial content. Introduce accounts, databases and community features only after discovery. Use reviewed PRs and preview deployments. Product repositories private by default; public documentation must be deliberately selected.

## Acceptance
Maintain existing public URLs and PWA identity, verify route isolation, preserve legacy history, and document rollback. No production migration before validation.
