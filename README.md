# 3DO 240p Fixes

<p align="center"><img width="820" src="banner.png"></p>

Patches for 3DO games that run too fast, freeze, or won't boot when the console is set to 240p mode.

Some Japanese Panasonic FZ-1 consoles have a switch that turns the usual 480i picture into 240p, and RGB mods like the [3DORGB](https://www.black-dog.tech/3dorgb.html) add the same option to other models. Most games play fine this way, but numerous others have issues running in 240p mode (see [this 3dodev.com wiki page](https://3dodev.com/documentation/games/region_locks_and_compatibility)). With these patches, they play the same in either mode.

Note that the Japanese version of "Wolfenstein 3D" isn't affected. The European version reportedly is, but it isn't covered here.

## Download Patches

Each disc has one patch for its ISO disc image and one for its BIN disc image (see the [Patching Instructions](#patching-instructions) section).

| Disc Image | Problem in 240p Mode | Patch |
|---|---|---|
| Brain Dead 13 Starring Fritz (Disc 1 of 2) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Brain.Dead.13.Starring.Fritz.Disc.1.of.2.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Brain.Dead.13.Starring.Fritz.Disc.1.of.2.240p.Fix.BIN.xdelta) |
| Brain Dead 13 Starring Fritz (Disc Rev. 1.1) (Disc 1 of 2) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Brain.Dead.13.Starring.Fritz.Disc.Rev.1.1.Disc.1.of.2.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Brain.Dead.13.Starring.Fritz.Disc.Rev.1.1.Disc.1.of.2.240p.Fix.BIN.xdelta) |
| Brain Dead 13 Starring Fritz (Disc 2 of 2) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Brain.Dead.13.Starring.Fritz.Disc.2.of.2.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Brain.Dead.13.Starring.Fritz.Disc.2.of.2.240p.Fix.BIN.xdelta) |
| Dragon's Lair (USA) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Dragon.s.Lair.USA.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Dragon.s.Lair.USA.240p.Fix.BIN.xdelta) |
| Dragon's Lair (USA) (Disc Rev. 1) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Dragon.s.Lair.USA.Disc.Rev.1.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Dragon.s.Lair.USA.Disc.Rev.1.240p.Fix.BIN.xdelta) |
| Dragon's Lair (Europe) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Dragon.s.Lair.Europe.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Dragon.s.Lair.Europe.240p.Fix.BIN.xdelta) |
| Dragon's Lair (Japan) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Dragon.s.Lair.Japan.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Dragon.s.Lair.Japan.240p.Fix.BIN.xdelta) |
| Escape from Monster Manor (USA) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Escape.from.Monster.Manor.USA.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Escape.from.Monster.Manor.USA.240p.Fix.BIN.xdelta) |
| Escape from Monster Manor (Europe) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Escape.from.Monster.Manor.Europe.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Escape.from.Monster.Manor.Europe.240p.Fix.BIN.xdelta) |
| Lemmings (USA) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Lemmings.USA.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Lemmings.USA.240p.Fix.BIN.xdelta) |
| Lemmings (Japan) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Lemmings.Japan.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Lemmings.Japan.240p.Fix.BIN.xdelta) |
| Novastorm (USA) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Novastorm.USA.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Novastorm.USA.240p.Fix.BIN.xdelta) |
| Novastorm (Japan) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Novastorm.Japan.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Novastorm.Japan.240p.Fix.BIN.xdelta) |
| Out of This World | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Out.of.This.World.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Out.of.This.World.240p.Fix.BIN.xdelta) |
| Out of This World (Disc Rev. 1) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Out.of.This.World.Disc.Rev.1.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Out.of.This.World.Disc.Rev.1.240p.Fix.BIN.xdelta) |
| Outer World | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Outer.World.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Outer.World.240p.Fix.BIN.xdelta) |
| Another World | Bonus game "Stalactites" runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Another.World.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Another.World.240p.Fix.BIN.xdelta) |
| Space Ace | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Space.Ace.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Space.Ace.240p.Fix.BIN.xdelta) |
| Space Ace (Disc Rev. 1) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Space.Ace.Disc.Rev.1.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Space.Ace.Disc.Rev.1.240p.Fix.BIN.xdelta) |
| Ultraman Powered | Black screen at boot. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Ultraman.Powered.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Ultraman.Powered.240p.Fix.BIN.xdelta) |
| Wolfenstein 3D (USA) | Runs at double speed. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Wolfenstein.3D.USA.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Wolfenstein.3D.USA.240p.Fix.BIN.xdelta) |
| Yuu Yuu Hakusho | Freezes. | [ISO](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Yuu.Yuu.Hakusho.240p.Fix.ISO.xdelta) / [BIN](https://github.com/DerekPascarella/3DO-240p-Fixes/releases/download/2026-12-25/Yuu.Yuu.Hakusho.240p.Fix.BIN.xdelta) |

## Patching Instructions

<img align="right" width="250" src="https://i.imgur.com/r4b04e7.png">The XDelta patch files shipped with this release can be used with any number of Delta utilities, such as [Delta Patcher](https://www.romhacking.net/utilities/704/).

Note that only one of the two patches is needed for each disc.

- **BIN Format (Redump)**  
  Those with a Redump disc image should use the patch labeled `[BIN]`.
- **ISO Format (TOSEC)**  
  Those with a TOSEC disc image should use the patch labeled `[ISO]`.

Before proceeding, ensure that the MD5 checksum of the original disc image matches the one listed in the [Checksums](#checksums) section.

1. Make a copy of the original disc image, along with its accompanying CUE file, if present.
2. Launch Delta Patcher, click the settings icon (appears as a gear), enable **Checksum validation**, and disable **Backup original file**.
3. Click the "Original file" browse icon and select your copy of the BIN or ISO file.
4. Click the "XDelta patch" browse icon and select the `[BIN]` or `[ISO]` patch for that disc, depending on the format of the disc image selected above.
5. Click "Apply patch" to overwrite the selected file with the patched version.
6. Verify the MD5 checksum of the patched disc image against the [Checksums](#checksums) section.

Leave the CUE file as-is, provided the filename of the disc image hasn't been changed.

## Checksums

Each ISO links to its TOSEC entry, and each BIN to its Redump entry.

| Disc Image | Original MD5 | Patched MD5 |
|---|---|---|
| [Brain Dead 13 Starring Fritz (Disc 1 of 2)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Brain%20Dead%2013%20Starring%20Fritz%20%281995%29%28ReadySoft%29%28US%29%28Disc%201%20of%202%29%5B%21%5D) (ISO) | `4D3F2AF336E571602E8EA01F8F534EEB` | `D7BFE257BB28430A86E6EB0207C8CFFC` |
| [Brain Dead 13 Starring Fritz (Disc 1 of 2)](https://redump.info/disc/55469) (BIN) | `575DD343076BCA267B1DC3F3ED2D76F1` | `0429D09BEBC66DC424946A7B1FBE199F` |
| [Brain Dead 13 Starring Fritz (Disc Rev. 1.1) (Disc 1 of 2)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Brain%20Dead%2013%20Starring%20Fritz%20v1.1%20%281995%29%28ReadySoft%29%28US%29%28Disc%201%20of%202%29%5B%21%5D) (ISO) | `3453EE6A026C6098CD15417290C0326F` | `0966B0BBDF9C3BFE4C1655F5169F7584` |
| [Brain Dead 13 Starring Fritz (Disc Rev. 1.1) (Disc 1 of 2)](https://redump.info/disc/76493) (BIN) | `8EA2AB2DBF52642A9CCA5958D5ED67C8` | `440DD676DFA67BB131D92261FF37B19A` |
| [Brain Dead 13 Starring Fritz (Disc 2 of 2)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Brain%20Dead%2013%20Starring%20Fritz%20%281995%29%28ReadySoft%29%28US%29%28Disc%202%20of%202%29%5B%21%5D) (ISO) | `DEF54F35F1A57FC1C8D49E64AB32C088` | `6AA03AC3D9E3FDED63BB8004136844A2` |
| [Brain Dead 13 Starring Fritz (Disc 2 of 2)](https://redump.info/disc/55470) (BIN) | `204D700DEFBC5F65CC078AC89D1A6794` | `94765B2560996589983B4872C0389F97` |
| [Dragon's Lair (USA)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Dragon%27s%20Lair%20%281993%29%28ReadySoft%29%28US%29%5B%21%5D%5BDH%2065003%5D) (ISO) | `63877B3FA78D6479A9CFB49E577E9D34` | `978A590AD4BD4C20EBA9DEFEA40F0C26` |
| [Dragon's Lair (USA)](https://redump.info/disc/88001) (BIN) | `8E3B094CD8C3BBA316556D8ACF48AE0E` | `F3AA232A95CFB0657829CE115F733DC4` |
| [Dragon's Lair (USA) (Disc Rev. 1)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Dragon%27s%20Lair%20%281993%29%28ReadySoft%29%28US%29%5B%21%5D%5BDH%2065003-2%5D) (ISO) | `788EF9727BC9A3B00DEEA04CC214F565` | `B656EAFA3A99FE6D6C80DFDCE543BDE8` |
| [Dragon's Lair (USA) (Disc Rev. 1)](https://redump.info/disc/16089) (BIN) | `B594B1139F792200068BB9A7A78686BB` | `236BA75EF7DE28ED279CB1DC51649476` |
| [Dragon's Lair (Europe)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Dragon%27s%20Lair%20%281994%29%28Elite%20-%20ReadySoft%29%28EU%29%28M4%29) (ISO) | `54E55F4637424FEE6762D5B5D25C3C20` | `D912013C2ADF2F84B8E0CB0A68CE22DE` |
| [Dragon's Lair (Europe)](https://redump.info/disc/95633) (BIN) | `AC0D588C2A4E3C7EACB933DBED3B4D84` | `1A498D4F5675491C2ACED62039946E97` |
| [Dragon's Lair (Japan)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Dragon%27s%20Lair%20%281993%29%28ReadySoft%29%28JP%29%5B%21%5D) (ISO) | `E162E3A4941DA1CFCDBFC93B51354C6B` | `CD84D700487D8388915B54F1E90FE452` |
| [Dragon's Lair (Japan)](https://redump.info/disc/24563) (BIN) | `42D866F8157237E5EBCF802DC23104BA` | `B9A1734BC808D9E25AB87AC69FEEAD0D` |
| [Escape from Monster Manor (USA)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Escape%20from%20Monster%20Manor%20-%20A%20Terrifying%20Hunt%20for%20the%20Undead%20%281993%29%28Electronic%20Arts%29%28US%29%5B%21%5D) (ISO) | `10CC1132C48C732987733430C9C8AF1F` | `26904854CF984B769310BC2F7B456433` |
| [Escape from Monster Manor (USA)](https://redump.info/disc/65182) (BIN) | `7387F48A956D43028444EF7259041107` | `7B048951EF443818BA8D9B06316FE59A` |
| [Escape from Monster Manor (Europe)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Escape%20from%20Monster%20Manor%20-%20A%20Terrifying%20Hunt%20for%20the%20Undead%20%281993%29%28Electronic%20Arts%29%28EU%29%5B%21%5D) (ISO) | `00402D686CF41B76E4B3B16540B4A616` | `2B94265859B0764EB64444648B9674D5` |
| [Escape from Monster Manor (Europe)](https://redump.info/disc/52163) (BIN) | `D070AD7A46D3456BAD36BCF4658620EB` | `3B5B00E08F6232F8E649CB33D9B2476F` |
| [Lemmings (USA)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Lemmings%20%281993%29%28Psygnosis%29%28US%29%5B%21%5D) (ISO) | `2A497EEE7E67201F5F293D53EDDEB998` | `82EE3856F3AA1125053799751545ADE8` |
| [Lemmings (USA)](https://redump.info/disc/57562) (BIN) | `4E4259F0878671F4EFEF32BBF62B496E` | `53DDFF1B87D2264FFAAF377929502429` |
| [Lemmings (Japan)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Lemmings%20%281994%29%28Electronic%20Arts%29%28JP%29%28en%29%5B%21%5D) (ISO) | `F2D064F442B0A1448F3A9EC9C7032BFF` | `9DAE997A6D69EFB5F78E8A7037459453` |
| [Lemmings (Japan)](https://redump.info/disc/20115) (BIN) | `544F816B2A75A5781423A729054A9140` | `2983FAFEAB744D8127194B1650BE4744` |
| [Novastorm (USA)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Novastorm%20%281994%29%28Psygnosis%29%28US%29%5B%21%5D) (ISO) | `E1216065F0D62056748486C2031392E3` | `A9C0AF1995E4E5EA200448004442E95D` |
| [Novastorm (USA)](https://redump.info/disc/59861) (BIN) | `96428FB860254000E766287ECBBC0C40` | `64F6D07BBD5C5D9EE56B019C3AE472BB` |
| [Novastorm (Japan)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Nova-Storm%20%281994%29%28T%26E%20Soft%29%28JP%29%5B%21%5D) (ISO) | `DE43A89D0A16BB8C3FBFAC0C94FDC14C` | `9EF4BC00AADF9349463C8DD9A1CFA5E2` |
| [Novastorm (Japan)](https://redump.info/disc/57605) (BIN) | `032F17DCC581AAC0B4E62AC5DB4F71E6` | `44EB70D3ED920ACC987B34C6738AEA5D` |
| [Out of This World](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Out%20of%20this%20World%20%281993%29%28Interplay%29%28US%29%5B%21%5D%5B45097-1%5D) (ISO) | `5836255753B0E961613E2174817C1EDC` | `42E7B0B8C3227C4FD0AC6DA96223069F` |
| [Out of This World](https://redump.info/disc/88189) (BIN) | `C824AF681C74F42B5AD139BE545D7BD5` | `3E005011EE0DD75BFD619F028136D23B` |
| [Out of This World (Disc Rev. 1)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Out%20of%20this%20World%20%281993%29%28Interplay%29%28US%29%5B%21%5D%5BCD3DO0230RE%5D) (ISO) | `E0774AC8605CBEC0CEB32868C44A6CE4` | `F73B06EF9BE1D6832AD9D072003DC16A` |
| [Out of This World (Disc Rev. 1)](https://redump.info/disc/72869) (BIN) | `BE58061C58E84029271F4A2888A24189` | `AAF633736CC64A8F6CE6AA0A7FF3F9C4` |
| [Outer World](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Outer%20World%20%281994%29%28Electronic%20Arts%29%28JP%29%28en%29%5B%21%5D) (ISO) | `0AAA4316483F6D0E68ECDBA28A79CC83` | `607FA50D83FACB3FE6F28A6703845A90` |
| [Outer World](https://redump.info/disc/39845) (BIN) | `B5E8FE43FB8FF816D8A4821E7A0E6906` | `8BB6D87ACD73C4B8734213DCFF63DA66` |
| [Another World](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Another%20World%20%281994%29%28Interplay%29%28EU%29%5B%21%5D) (ISO) | `A8DA68968115892AAB1CA52A6CA842BB` | `FD4C43661DBA07FAE67A6BEE38BA0ABC` |
| [Another World](https://redump.info/disc/128994) (BIN) | `BC9DD627428B9B3F607CD75FA3FD1D82` | `7362683587CE502CDF1DC891276ABA81` |
| [Space Ace](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Space%20Ace%20%281995%29%28ReadySoft%29%28US%29%5BDH%2065008%5D) (ISO) | `D511FA13781D7C705C093942EB0408BD` | `2C8C70DF07EDBB138F3734438EE3F22F` |
| [Space Ace](https://redump.info/disc/93423) (BIN) | `9A5D86C51D3C0DAF92A6F55A92F60301` | `A110B07FD226625BB8A1BF0DEBFA4D89` |
| [Space Ace (Disc Rev. 1)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Space%20Ace%20%281995%29%28ReadySoft%29%28US%29%5B%21%5D%5BDH%2065008%20RE-1%5D) (ISO) | `212E79E5C9B9E7DF440894F62EC8FBB0` | `159B961E525B52923301EBAD2496C78E` |
| [Space Ace (Disc Rev. 1)](https://redump.info/disc/45876) (BIN) | `C10D0465AFC9531C4EEA4683DAFB024F` | `279DB7BE29FA0B6773867441856F6CAD` |
| [Ultraman Powered](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Ultraman%20Powered%20%281994%29%28Bandai%29%28JP%29%5B%21%5D) (ISO) | `21F4B5B3FB6D767527BE50F4866F3FF6` | `B9411C60C95B5223AF7DC52C4C3389EF` |
| [Ultraman Powered](https://redump.info/disc/44527) (BIN) | `F62017DCB4CCEE801B190B7BA0087400` | `4780935C5B588FB4AA1A8C4EF9296F6E` |
| [Wolfenstein 3D (USA)](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Wolfenstein%203D%20%281994%29%28Interplay%29%28US%29%5B%21%5D) (ISO) | `991AF73175EC72909BD0D62C10265A1F` | `ACB4EDB527BF9C5A6EC4AEA9F4AD3CFC` |
| [Wolfenstein 3D (USA)](https://redump.info/disc/16087) (BIN) | `B635FB5F28F8C0A058BD40A2FB79337C` | `7D2E52863F7F11C30FFF139F7C8E5EB7` |
| [Yuu Yuu Hakusho](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Games/Yuu%20Yuu%20Hakusho%20%281994%29%28Tomy%29%28JP%29%5B%21%5D) (ISO) | `04A77286AE05585B9B8889093E727BFC` | `CB850026A0E983936E210DDE49C43007` |
| [Yuu Yuu Hakusho](https://redump.info/disc/39247) (BIN) | `27CD7FC858669444994D41F0BD389141` | `7235A869B9E58E2CCDDB4B6DA6DC67AF` |

## About the Problem

The 3DO's operating system keeps a count of how many times the screen has been drawn, which goes up 60 times a second on an NTSC console. It's called `gf_VBLNumber`, and any game can read it.

A 480i picture is made of two fields that take turns, one with the odd lines and one with the even lines. Every time the OS adds one to its count, it also checks that the count is odd during one field and even during the other, and adds one more if it isn't. In 480i, that extra one is never needed.

In 240p mode the console sends the same field every time, so the check fails on every draw. The count goes up by two instead of one, and it never switches between odd and even.

Most of the games on this list use that count as their clock, so they run twice as fast.

"Ultraman Powered" and "Yuu Yuu Hakusho" instead wait for the count to switch between odd and even before carrying on. In 240p mode it never does, so the first sits on a black screen and the second freezes.

## About the Fix

The OS keeps a second count of screen draws in its timer device, and that one isn't affected by 240p mode, as documented on the [3dodev.com wiki](https://3dodev.com/documentation/hardware/opera/240p_mode).

Every place a game reads `gf_VBLNumber` was changed to call a small new routine that reads the timer's count instead. The routine adds a fixed offset so that, in 480i, the game gets the same number it would have read before.

Here's a before and after example of one of those places.

```
original                       patched
ldr  r0, =GrafBase             ldr  r0, =GrafBase
ldr  r0, [r0]                  str  lr, [sp, #-4]!
ldr  r0, [r0, #0x74]           bl   ReadTimerCount
```

The routine is small enough to fit in unused space in or right after each program file. Only "Wolfenstein 3D" needed its main executable expanded to fit the new code.
