# HJ GROUPS OF FILES — Maintenance Status

Date: 2026-10-08

## Role

HJ GROUPS OF FILES is an independent maintenance utility in the HJ GROUPS ecosystem.

Final architecture rule:
- It must never be called by the HJ website or production streaming Worker at request time.
- Its Telegram indexing/compression capability may be used only as explicitly controlled maintenance tooling.
- GitHub Actions may run heavy compression/splitting as ephemeral maintenance work.
- No always-on runtime is required for the website or streaming architecture.

## This phase

Production behavior changed in this repository: NO.

The ~950-episode catalog was bulk-migrated/compressed/uploaded: NO.

Original Telegram media deleted: NO.

Telegram session regenerated: NO.

Website/streaming runtime dependency introduced: NO.

## Verified boundary change

The HJ Web Supabase project now has a dedicated `public.streaming_media_sources` mapping table owned by the website/streaming architecture.

The corrected HJ-Telegram-Streaming review branch reads its mapping from HJ Web Supabase instead of the HJ GROUPS OF FILES `telegram_media_index` table.

The new mapping table is currently empty (verified SQL row count: 0), so no existing Files-repo mappings were modified or copied.

## Maintenance rules

- Do not bulk-map the 950 episodes.
- Do not fabricate Telegram `file_id` values.
- Do not replace/delete original Telegram media as part of this migration.
- Do not make the Files repo a website runtime dependency.
- Future compression/splitting must run through controlled GitHub Actions workflows.
- Large-media handling target is separately-created <=19 MB derivatives/chunks uploaded to Telegram; the original source remains untouched.
- Any future mapping must be based on an authoritative Telegram result and recorded deliberately.

## NOT VERIFIED / future work

- The existing maintenance workflows have not been reworked in this phase.
- The existing compression runner still requires a separate safety review before any use on production originals.
- No bulk 950-item operation is authorized or completed.
- Final lazy mapping/verification workflow still needs to be implemented and tested on a tiny controlled media set.
- Website runtime independence from this repository must be regression-tested after the web/streaming migration is completed.

## Status

PARTIALLY COMPLETED — Files remains an independent maintenance utility. No production content operation was performed in this phase.


## 2026-10-08 phase update

Verified code changes:
- The former 5-minute scheduled maintenance trigger was removed from `.github/workflows/telegram-maintenance.yml`.
- Automatic Telegram media-index refresh was removed from that workflow.
- A manual, single-message lazy mapper was added at `scripts/streaming_lazy_mapper.py`.
- Manual workflow `.github/workflows/streaming-lazy-mapping.yml` accepts exactly one content kind and one Telegram message ID.
- The mapper verifies the authoritative Telegram `file_id` through Pyrogram and writes only the selected <=20 MB single-part mapping to HJ Web Supabase.
- It does not edit/replace the original Telegram message and does not delete Telegram media.
- Required web-database secrets are referenced only as GitHub Actions secrets; no secret values were committed.

NOT VERIFIED:
- The manual mapper has not been run with real GitHub Actions secrets in this phase.
- The preservation-safe >20 MB split/upload workflow and streaming Worker reassembly are not implemented yet.
- The legacy compression runner still contains in-place `edit_message_media` behavior and must not be used for production originals until replaced by the preservation-safe maintenance path.

No 950-item bulk operation was performed.


## Phase 2026-10-08 — latest checkpoint

### Implemented
- Legacy automatic 5-minute maintenance trigger is removed.
- Automatic bulk Telegram media-index refresh is removed from the maintenance workflow.
- Legacy in-place `compression_runner.py` execution is fail-closed and is no longer invoked by the maintenance workflow because it could replace original Telegram media.
- Added manual `streaming_lazy_mapping.yml` for exactly one mapping at a time. It reads one exact `telegram_media_index` row from the Files Supabase project and verifies the stored Bot API `file_id` through official `getFile` before writing the HJ Web mapping.
- Added manual `streaming-split-one.yml` for exactly one original Telegram message at a time. It uses the existing personal Telegram user-session secret for maintenance download only, creates new <=19 MiB derivative Telegram document messages, verifies uploaded message/file sizes, then writes the HJ Web multi-part mapping. The original Telegram message is never edited/deleted.
- No Telegram session was regenerated.

### NOT VERIFIED
- Neither new manual workflow has been executed with real secrets in GitHub Actions.
- No production content was split or mapped.
- No 950-row/bulk operation was performed.
- Preservation-safe compression (as distinct from byte splitting) is still pending; the old in-place compressor must remain disabled.

### Safety
Only newly-created derivative chunk messages may be removed on a failed run. Original Telegram media is never part of cleanup.


## Streaming mapping integrity update — 2026-12-03

The manual single-message and split-one workflows are being updated to populate the HJ Web `streaming_media_sources.sha256` field.

- Single-message lazy mapping still reads exactly one source row, verifies the Bot API `file_id`, downloads only that one source (<=19 MiB) in bounded 1 MiB blocks, computes SHA-256, and writes one verified mapping.
- Split-one still processes exactly one selected original message. It splits into <=19 MiB chunks, with a maximum of 20 parts per media item to match the Cloudflare Worker request cap.
- Each newly uploaded part is re-read from Telegram, its size is checked against the local part, and SHA-256 is computed locally before the mapping insert.
- Post-write verification now checks each part's SHA-256 as well as message ID, file ID, size, part index, and assembled size.
- The original Telegram source message remains untouched. Cleanup applies only to newly-created derivative chunk messages if the mapping fails.
- The Worker uses SHA-256 to validate each cached chunk before serving it. The HJ Web migration adding the nullable `sha256` column and source-group uniqueness is pending in HJ-GROUPS-WEB PR #13; do not run these updated workflows against Production until that migration is approved and applied.
- The HJ Files `BOT_TOKEN` secret must be the exact same Telegram bot token as the Worker `TELEGRAM_BOT_TOKEN`. Bot API `file_id` values are bot-specific and cannot be reused across different bots.
- No bulk scan or bulk mapping of the approximately 950 episodes is performed.

**Verification:** code changes are on this review branch only. No GitHub Actions workflow with live Telegram secrets was run for these changes; no Telegram upload or HJ Web mapping was executed.
