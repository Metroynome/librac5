# Ratchet & Clank: Size Matters regional moby audit

606 unique native class signatures; 606 named; 0 unnamed.

The header stores class signatures. MOBY-FORMS.csv maps classes to form/model candidates; MOBY-MODELS.csv inventories model resources, including scenery and shared assets. Instance indices and signatures are not class IDs. Model byte differences do not automatically mean playable skins.

CINEMATIC-CATALOG.csv includes animation resources, scripts where available, and all listed movies. It does not fabricate actor IDs for prerendered footage. No runtime-spawn completeness claim is made.

| Region | Disc | Archives | Gameplay files | Authored | Pooled | Models | Animation banks | Movies |
|---|---|---|---|---|---|---|---|---|
| ntscu | SCUS_976.15 | 56 | 24 | 8391 | 13112 | 2001 | 314 | 60 |
| pal | SCES_550.19 | 58 | 25 | 8394 | 13122 | 2002 | 314 | 75 |
| ntscj | SCPS_151.20 | 58 | 25 | 8394 | 13145 | 2002 | 314 | 56 |

## Evidence and limits

- All available PS2 regions scanned: NTSC-U, PAL and NTSC-J.
- Class signatures come from BOG v60 type records at +0x24 and native registration pairs; model signatures come from separate form records.
- Ten form signatures are absent from named WAD model resources. Nine have exact native NTSC-U skin-descriptor path matches, retained in MOBY-FORMS.csv; 0xb00ae093 remains an unresolved model resource. Skin descriptor paths are not proof of a particular PAK record mapping.
- The authored class signature 0x5149c3b4 is registered as TMRobotTorsoB although hashing that name yields a different value. The actual registration value is preserved; class IDs are never regenerated from labels.
- The scan inventories saved definitions, pools and native registrations. It does not claim runtime execution of every spawn path or recovery of identifiers from movie pixels.

## Source manifest hashes

- ntscu: `06ca4855f6816208509b821f28482da4eb7b79569b5edda4da371b07bdd3dd8c`
- pal: `bfc63db158c05738ef4ada4a7384e3f45e311fd5b275a6f86032a7b4c409a64c`
- ntscj: `ad3aa927d58bf70c8088518da700cb6faa6574f7785e978ba8d430352b1d819d`

## Separate skin packages

All 13 disc PAK containers per region were indexed separately from WAD assets. ART/HEROSKIN.PAK contains 20 decoded model records and 36 texture records. Its entire SHA256 is identical across all three regions: `935ab4524b6199aad3062e11c43a7e38c5a838da1cfedfa0471d5fd75a246f6a`. PAK record indices and material names in MOBY-SKINS.csv are not invented model signatures.
