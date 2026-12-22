# Extra Bases — Development Remnants

December 9, 2026 · v20261209-0001

## Production ROM scan

All four members of roms/original/ebases.zip were decompressed and their CRC32 values independently matched: m761a 34422147, m761b 4F28DFD6, m761c BFF6C97E, m761d 5173781A. Total 16,384 bytes. Printable ASCII runs of five or more bytes were examined. No literal -->, <-- or runs of three or more dollar signs were found, including across ROM boundaries. Game strings and font masks account for prominent printable sequences. The DEPOSIT 2 COINS string crosses $2FFF/$3000.

Additive sums modulo 256 are $4C, $51, $BF, $CB respectively. The terminal $80 at $3FFF follows the 172-entry table at $3EA7–$3FFE; its purpose remains unresolved. Sea Wolf II's four-ROM $FF checksum convention does not hold here.

## Comparative font assets

Matching printable font byte sequences in Sea Wolf II and Extra Bases occur at address pairs $119F/$02DB, $11B7/$02F3, $11C4/$0300, $11D8/$0314, $11EC/$0328, $124A/$0340, $12A9/$039F, $12CB/$03C1, $1311/$0407 and $1335/$042B. This is sequence-level evidence of shared font assets; full glyph-by-glyph comparison remains open.

## Source and host configuration

The versioned source in src/terse/extra-bases-11-20-79-v20261026-0001.terse includes reconstructed XC support. Block 33 configures ROMSTART $4000, PSTACK $F000, RAMSTART $F800, RSTACK $F400. Block 94 configures $0000, $7F80, $7C30, $8000 respectively, matching the production layout. Both use EXTRABASES.ROM. These configurations are evidence from the working reconstruction, not independent proof of the historical configuration.

Master loader screens retain SYSAVE messages for blocks 310, 400, 450 and 500. Search signatures for future titles include SYSAVE, ROMHERE, OBJECT-FILE, XCBEG, XCEND, HERE-, .eot and editor markers. Verify against the original printed source before assigning historical provenance.

## Disk byte correlation

Retrieved and decoded three DNA TERSE Workbench disk images. Indexed every 16-byte production ROM window with at least five distinct byte values, scanned all disk offsets, extended exact matches rightward, and suppressed matches with equal preceding bytes. Counts are matching sequences, not independent artifacts; low-diversity seeds are intentionally excluded. Block numbers are zero-based physical 1024-byte offsets, not reconstructed host addresses.

| Disk | Bytes | Matches |
|---|---:|---:|
| xc-1979.dnaimg | 630784 | 1 |
| extra-bases-11-20-79.dnaimg | 524288 | 37 |
| extra-bases-final.dnaimg | 524288 | 37 |

The standalone 1979-compatible XC image matches 25 bytes at ROM $0176, disk offset $0E23 (block 3 + $223). The target source places CODE DO at $0176. Prefix: 11 FA FF DD 19 E1 D1 DD 75 00 DD 74 01 DD 73 02 DD 72 03 DD. This is native loop machinery, not an orphan host thread.

Both EB disk images match 27 bytes at ROM $0176 / disk $0389 and 28 bytes at ROM $0191 / disk $03AB. Both also match target token table spans $3EA7 (24 bytes, disk $6D715, block 437 + $315) and $3ECB (30 bytes, disk $6D731, block 437 + $331), within the FS.XC allocation.

Long text matches include ROM $2FC4 / disk $4C058 (36 bytes, block 304), $2FFD / $4C105 (37 bytes, block 304), $3117 / $4C504 (33 bytes, block 305), $31D7 / $4C684 (35 bytes, block 305), $391E / $1FA98 (33 bytes, block 126), and $39D5 / $1FC57 (33 bytes, block 127). These are game-string source correspondences.

The WB manifests identify both EB disks as reconstructions using the July 1982 Gas Root bootstrap and the final disk as using reconstructed EB XC/runtime. The standalone 1979 XC is described as 1979-compatible, not an untouched historical capture. Matches establish correspondence, not independent historical leakage or provenance. No recognizable orphan editor screens were found in the printable pass. Binary host dictionary parsing, high-bit text and shorter structured matches remain open; the 16-byte scan does not exclude them.

No ROM, assembly, build output or WB disk was modified. No build or emulator test was performed.

References: [WB disks](https://github.com/lizard43/dnaTERSE-WB/tree/main/disks), [annotated TERSE](../src/terse/README.md), [disassembly](../src/eb_disassembly.asm).

## Final structural pass

Used the host header layout documented by WB tools/native-dictionary-observer.mjs and tools/disassemble-xc-1979.mjs: little-endian link, flags/length byte masked with $1F, name, execution token immediately following the name.

Scanned all ROM offsets for names of 3–16 bytes beginning with a letter and continuing with alphanumeric or common TERSE punctuation. Found 54 lexical header candidates. Tested descending triples under a common relocated base; two apparent triples resulted, both false positives:
- Base $1462: $2FC2 EPOS, $2FC3 POSIT, $2FFC POSIT; overlapping game strings.
- Base $2A4A: $03BE ffv, $19CF INN, $3A13 POSIT; font mask and game strings.

No validated linked host header chain under this heuristic. Shorter names, other header forms, isolated unnamed threads and noncontiguous captures are not excluded. A seven-bit mask across every byte revealed no SYSAVE, ROMHERE, OBJECT-FILE, XCBEG, XCEND, HERE-, .eot, VPTR, XC-KERNEL, EXTRABASES, all done, editor arrows or repeated dollar markers. No masked uppercase text run of at least ten characters containing four consecutive letters and at least one high-bit byte was found under the tested alphabet (letters, digits, space, period, colon, slash, hyphen).

The final ROM bytes are 3A 59 35 A0 30 34 3B 43 02 36 0A 5B 3D 0B 3D E1 3C C9 3D 8C 3D 66 1F 25 37 8F 3E 4E 3E 02 01 80. The last token address is $0102; terminal $80 follows it. Whole-image additive sum $27 and XOR $A5. Neither establishes a checksum role; retain the byte as original data without assigning a purpose.

Close this initial EB remnant sweep with no validated orphan host dictionary or source screen, while preserving positive evidence of kernel lineage, shared font sequences and source-to-target correspondence. No exhaustive proof of absence is claimed.
