# Ratchet & Clank: Size Matters unresolved mobys

0 inventoried class signatures lack native class names. A named native class does not imply fully verified behavior or a recovered model for every form.


## Coverage limits

- All available PS2 regions scanned: NTSC-U, PAL and NTSC-J.
- Class signatures come from BOG v60 type records at +0x24 and native registration pairs; model signatures come from separate form records.
- Ten form signatures are absent from named WAD model resources. Nine have exact native NTSC-U skin-descriptor path matches, retained in MOBY-FORMS.csv; 0xb00ae093 remains an unresolved model resource. Skin descriptor paths are not proof of a particular PAK record mapping.
- The authored class signature 0x5149c3b4 is registered as TMRobotTorsoB although hashing that name yields a different value. The actual registration value is preserved; class IDs are never regenerated from labels.
- The scan inventories saved definitions, pools and native registrations. It does not claim runtime execution of every spawn path or recovery of identifiers from movie pixels.
