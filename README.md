# Diablo II 1.08: proprietary build inputs

The 1.08 build reads the same files as 1.07: the 1.04b files plus the two 1.07 expansion icons, which 1.08 keeps. This branch starts as a copy of branch v1.07.

| File | Source | Kind | RVA | Bytes | SHA-256 |
|---|---|---|---|---:|---|
| `Bnclient/rdata/0x1001c000.bin` | Bnclient.dll | data table (.rdata) | `0x1C000` | 256 | `51a88a680b274a49d14f9977ebee396e3af09bc0dc037b9063371c5a66e25a7f` |
| `D2CMP/data/0x1002f97c.bin` | D2CMP.dll | data table (.data) | `0x2F97C` | 5,120 | `53615036e1409ca9eedf1088a719e5a0504f31651a99b828bd6baa7375ca9495` |
| `D2Client/rsrc/102.ico` | D2Client.dll | RT_GROUP_ICON 102 | `0x184B58` | 766 | `f5c48621fec2f76713cb262b093e5fe11aa50ff20d2d198e59af1d106226b8d9` |
| `D2Client/rsrc/RT_ICON-1.bin` | D2Client.dll | RT_ICON 1 | `0x184870` | 744 | `e6717c9a32c599e6c537c520d986b98a0e1943713fbb472c7ea6052450b98699` |
| `D2Server/rsrc/IDI_APP.ico` | D2Server.dll | RT_GROUP_ICON IDI_APP | `0x2F100` | 766 | `e0f52e2216ab4109bcb1b2687f2e9498d1899e0a970ccaad66f6437b00263e83` |
| `D2Server/rsrc/RT_ICON-1.bin` | D2Server.dll | RT_ICON 1 | `0x2EE18` | 744 | `336cc3ffafe8d65ed6afd21c0ea09593c4d9eac6dc4b399f5524efc2d0cb42bd` |
| `D2VidTst/rsrc/104.ico` | D2VidTst.exe | RT_GROUP_ICON 104 | `0x1BB20` | 1,078 | `c343e17d7001c0a51ca631c84c0cb3506778b504f12a7eac5394281bdf2180ca` |
| `D2VidTst/rsrc/RT_ICON-1.bin` | D2VidTst.exe | RT_ICON 1 | `0x1B710` | 744 | `4a70a86a804083e6d32359d97cc1d8c964d038f2c3f9c8d0e46a7fa17760ea88` |
| `D2VidTst/rsrc/RT_ICON-2.bin` | D2VidTst.exe | RT_ICON 2 | `0x1B9F8` | 296 | `c4e7ad303e5f0065c4f85821c7ac42e3f25331a71be17464a0dd9df88644d410` |
| `DiabloII/rsrc/101.ico` | Diablo II.exe | RT_GROUP_ICON 101 | `0x07570` | 1,078 | `ee0d67e0d20bfdd731062ce1a0f77b1cea0a7d684aa51721b4d3c419f51ce26e` |
| `DiabloII/rsrc/RT_ICON-1.bin` | Diablo II.exe | RT_ICON 1 | `0x07160` | 744 | `6ebf60b6d7cb5df638ba8d8c3e6870b5c90e74dd52dc51d9d93310acb066568a` |
| `DiabloII/rsrc/RT_ICON-2.bin` | Diablo II.exe | RT_ICON 2 | `0x07448` | 296 | `02201001dfe466905ac8906a7111d45a25c4143f4232fd9ceff258d9c8051111` |
| `Game/rsrc/101.ico` | Game.exe | RT_GROUP_ICON 101 | `0x3D920` | 1,078 | `478fd22b7e0d91c009a766cc6d15bffde96b2e3a65b0f82afd44c8a73db8894d` |
| `Game/rsrc/102.ico` | Game.exe | RT_GROUP_ICON 102 | `0x3DD58` | 1,078 | `4c7cf5631aae85317d6b35209222700ff9dd50885314f4412b970a813dfb6068` |
| `Game/rsrc/RT_ICON-1.bin` | Game.exe | RT_ICON 1 | `0x3D510` | 744 | `0c1fe70fb22805a0dfc10409d3c548a213d3963d1730fa4325b700248bee09a5` |
| `Game/rsrc/RT_ICON-2.bin` | Game.exe | RT_ICON 2 | `0x3D7F8` | 296 | `3011be8eb8dd19d79d08082b5fb09e7a8ccc0548b7d183b6ff6de34aac6c2a23` |
| `Game/rsrc/RT_ICON-3.bin` | Game.exe | RT_ICON 3 | `0x3D948` | 744 | `149b2b9cd8d13c0c6a4f74f014ea48edf1dcddb0d0af275599243fe7c0618a4f` |
| `Game/rsrc/RT_ICON-4.bin` | Game.exe | RT_ICON 4 | `0x3DC30` | 296 | `2184578b5f74d6b34fcf33499287955ccb1ce307ecbde8e5ba4dcb89f22d732a` |
| `Storm/rsrc/BLIZZARDKEY.bin` | Storm.dll | type 256 "BLIZZARDKEY" | `0x3E240` | 84 | `59d13e8e08b95be3413fab49d724cb913bad527134638bafcad0c0aa35837be9` |
| `Storm/rsrc/SYSTEMPALETTE.pcx` | Storm.dll | type 256 "SYSTEMPALETTE" | `0x3E298` | 899 | `4d0e296ea43dc6eaf5e96c913ef1640ef8da08b5cc16580403413b32df05ab6e` |
| `Storm/rdata/0x10030750.bin` | Storm.dll | data table (.rdata) | `0x30750` | 2,322 | `40aa56a35549261f51545f334eedeffa6188ecfc3ed04f4ff83faf83b9184c05` |

## Added for 1.04b

D2VidTst.exe 1.04b (sha256 `78d6a6b3a53e99672b36b2ab5ab5d88d012c0fa8d777951b3b166a61abef1df6`) adds localized dialogs and string tables for eight languages. All other files above are the 1.00 set, byte-identical in 1.01 - 1.04b.

| File | Source | Kind | RVA | Bytes | SHA-256 |
|---|---|---|---|---:|---|
| `D2VidTst/rsrc/1028/DIALOG-101.bin` | D2VidTst.exe | RT_DIALOG 101, language 1028 | `0x22A10` | 248 | `bdf7f1847d941d455c365f6c58225955000ec004efdb9d0d73d901ff7eaf91be` |
| `D2VidTst/rsrc/1028/DIALOG-102.bin` | D2VidTst.exe | RT_DIALOG 102, language 1028 | `0x22798` | 504 | `11b4d6cd0e1f1df2fd0bfc516d90918e4a0a00f493b9c3069bc9896ce442905c` |
| `D2VidTst/rsrc/1028/DIALOG-104.bin` | D2VidTst.exe | RT_DIALOG 104, language 1028 | `0x22990` | 122 | `e7a590652438e970ba5361aeb3cdd29c1b5c1e6bb71feaa529f0a572831dba27` |
| `D2VidTst/rsrc/1028/DIALOG-105.bin` | D2VidTst.exe | RT_DIALOG 105, language 1028 | `0x22668` | 298 | `4fdb99789d2e7c8629f4684b37ebe1e23069a8e79f1b27b5a7761e5303f81e56` |
| `D2VidTst/rsrc/1028/STRING-1.bin` | D2VidTst.exe | RT_STRING 1, language 1028 | `0x2E748` | 908 | `be73a13f000d99f80dc2ce899d3b926fb13497aa55a75e60134534046025f1fa` |
| `D2VidTst/rsrc/1028/STRING-2.bin` | D2VidTst.exe | RT_STRING 2, language 1028 | `0x2EAD8` | 936 | `7d0d80cc564fba33e5f7068f6845759fd7e47cd8526c3c6ae39c5b264462d2d0` |
| `D2VidTst/rsrc/1028/STRING-3.bin` | D2VidTst.exe | RT_STRING 3, language 1028 | `0x2EE80` | 764 | `cb1c5a67ac9ee2ac0677b4ab6cc514ab05125b439747e891038a48b79a716af1` |
| `D2VidTst/rsrc/1031/DIALOG-101.bin` | D2VidTst.exe | RT_DIALOG 101, language 1031 | `0x1FD38` | 304 | `83f061f22187e12c3394914be7b890f72d6a33b86a5c8da30039c8d3cd46e48c` |
| `D2VidTst/rsrc/1031/DIALOG-102.bin` | D2VidTst.exe | RT_DIALOG 102, language 1031 | `0x1FE68` | 500 | `12ce993e188a50b0422eb4434da1dd5dd82739251f761d67c57f323d2d2d1372` |
| `D2VidTst/rsrc/1031/DIALOG-104.bin` | D2VidTst.exe | RT_DIALOG 104, language 1031 | `0x20060` | 122 | `e7a590652438e970ba5361aeb3cdd29c1b5c1e6bb71feaa529f0a572831dba27` |
| `D2VidTst/rsrc/1031/DIALOG-105.bin` | D2VidTst.exe | RT_DIALOG 105, language 1031 | `0x200E0` | 322 | `a1804736ea5314bab8851537a2755d87ff73916ef5195b51563aafa93ef9c8d9` |
| `D2VidTst/rsrc/1031/STRING-1.bin` | D2VidTst.exe | RT_STRING 1, language 1031 | `0x27000` | 2,672 | `672d096bede29c1d60524023a3f2a949f0d84545f667945909cd05f36b25f044` |
| `D2VidTst/rsrc/1031/STRING-2.bin` | D2VidTst.exe | RT_STRING 2, language 1031 | `0x27A70` | 3,068 | `e9ddac3a45297d5e19690d7e7bf681f3f6fcdbc172216389f4395d6b87849dc0` |
| `D2VidTst/rsrc/1031/STRING-3.bin` | D2VidTst.exe | RT_STRING 3, language 1031 | `0x28670` | 2,366 | `127922df0f612aa1c00427c1610d9820908961d41be19da62b7be894d933dd0d` |
| `D2VidTst/rsrc/1034/DIALOG-101.bin` | D2VidTst.exe | RT_DIALOG 101, language 1034 | `0x1F3D8` | 294 | `d1505931115c4216ea3c47269e6830dd188050dde5f3ee65a02fcf1bc7ce3ddb` |
| `D2VidTst/rsrc/1034/DIALOG-102.bin` | D2VidTst.exe | RT_DIALOG 102, language 1034 | `0x1F500` | 534 | `1e81817f3274a4293ec9307d32212c350e127fd1a5ca8096a17de5f3635c1539` |
| `D2VidTst/rsrc/1034/DIALOG-104.bin` | D2VidTst.exe | RT_DIALOG 104, language 1034 | `0x1F718` | 148 | `ebe4b06e96a1ba7c49a93e9a63fa1838f9c4b9b69ec3db9ec6c2154921a7fb0e` |
| `D2VidTst/rsrc/1034/DIALOG-105.bin` | D2VidTst.exe | RT_DIALOG 105, language 1034 | `0x1F7B0` | 336 | `1b2ae5578c738c5080c9b3ffc79a32a2d9889c168d20c7d57496e5f6d51d2875` |
| `D2VidTst/rsrc/1034/STRING-1.bin` | D2VidTst.exe | RT_STRING 1, language 1034 | `0x25280` | 2,520 | `16f85e170b20ec38c95dfddf6b7df8b4227e4296daf2c09b8c419f94330a4bf6` |
| `D2VidTst/rsrc/1034/STRING-2.bin` | D2VidTst.exe | RT_STRING 2, language 1034 | `0x25C58` | 2,792 | `9247ae7de4179c766b779219d11df42e1e94adfe5829de8bec8b7b191f7444ca` |
| `D2VidTst/rsrc/1034/STRING-3.bin` | D2VidTst.exe | RT_STRING 3, language 1034 | `0x26740` | 2,234 | `083aa99cae3dea07f91f6d22fb4e901fad5cd9b81e4feada9acf9ea28da4a6a0` |
| `D2VidTst/rsrc/1036/DIALOG-101.bin` | D2VidTst.exe | RT_DIALOG 101, language 1036 | `0x20660` | 334 | `107b091c14e780b1c868783eb21f8de01a1bdafed7b5190bde110adafda02b82` |
| `D2VidTst/rsrc/1036/DIALOG-102.bin` | D2VidTst.exe | RT_DIALOG 102, language 1036 | `0x207B0` | 560 | `bb95c29c43113fe5b83262e80f88f572a306690d9e79f8ea93bf24f06419c36e` |
| `D2VidTst/rsrc/1036/DIALOG-104.bin` | D2VidTst.exe | RT_DIALOG 104, language 1036 | `0x209E0` | 126 | `1e0d21a6d1d0e536bf2b9d70c2db8d2159547cd2a13c9e1e2e393a57c067a395` |
| `D2VidTst/rsrc/1036/DIALOG-105.bin` | D2VidTst.exe | RT_DIALOG 105, language 1036 | `0x20A60` | 314 | `135f9ce5798df1a22ae429ccfc39bbcc510b2987658d792e93efd8abc914d061` |
| `D2VidTst/rsrc/1036/STRING-1.bin` | D2VidTst.exe | RT_STRING 1, language 1036 | `0x28FB0` | 2,700 | `41b05329d88f46a2997d2ed72920d2b03aa2baf68b0fe5ee05a3a4642d3e22e6` |
| `D2VidTst/rsrc/1036/STRING-2.bin` | D2VidTst.exe | RT_STRING 2, language 1036 | `0x29A40` | 3,018 | `f95362a5e11d687831582b8a1f1ed437550ae41198d67cb02e72c81e9a64d2e7` |
| `D2VidTst/rsrc/1036/STRING-3.bin` | D2VidTst.exe | RT_STRING 3, language 1036 | `0x2A610` | 2,220 | `c42d52edfdfc5da3df51615d9cad0b4b034e3c8a9e8c8cf63706eef087de2551` |
| `D2VidTst/rsrc/1040/DIALOG-101.bin` | D2VidTst.exe | RT_DIALOG 101, language 1040 | `0x20FD8` | 294 | `1a32e650110e657cb5f4b80b276452bea0e9d603a195b4c0b7eafea4aeba8cab` |
| `D2VidTst/rsrc/1040/DIALOG-102.bin` | D2VidTst.exe | RT_DIALOG 102, language 1040 | `0x21100` | 560 | `3c3990f33504415c62f071173e2ddc68a428f25a4a303e7ec55e12f0f8a2b241` |
| `D2VidTst/rsrc/1040/DIALOG-104.bin` | D2VidTst.exe | RT_DIALOG 104, language 1040 | `0x21330` | 142 | `c43287a4cd0e7505f2ed9ae741c49f3b472b0d1eb07790c2fc3654ff2c82bd71` |
| `D2VidTst/rsrc/1040/DIALOG-105.bin` | D2VidTst.exe | RT_DIALOG 105, language 1040 | `0x213C0` | 334 | `8337b315de4db2260e51418cb19dedd1c9d05fb6eedc351f581f52591feba706` |
| `D2VidTst/rsrc/1040/STRING-1.bin` | D2VidTst.exe | RT_STRING 1, language 1040 | `0x2AEC0` | 2,246 | `e3bfc6fd0c14d260ac2d3e43d95d0c4059ccc4e3d32c1dbdaee7946add7f9140` |
| `D2VidTst/rsrc/1040/STRING-2.bin` | D2VidTst.exe | RT_STRING 2, language 1040 | `0x2B788` | 2,550 | `0bada11e775d5212942fcb83376760077ea2d7a933e7f45e42c2390dba31dba9` |
| `D2VidTst/rsrc/1040/STRING-3.bin` | D2VidTst.exe | RT_STRING 3, language 1040 | `0x2C180` | 2,108 | `7d67970aca318c00b9b26ece0d142e79592ffe6fdf9cd7b833a65799095978d0` |
| `D2VidTst/rsrc/1041/DIALOG-101.bin` | D2VidTst.exe | RT_DIALOG 101, language 1041 | `0x21CD8` | 244 | `d2611bbfee7fe8e7be2fb6e08ec52fa8ba6aa56482d7d4e06c7903b051158561` |
| `D2VidTst/rsrc/1041/DIALOG-102.bin` | D2VidTst.exe | RT_DIALOG 102, language 1041 | `0x21A70` | 488 | `e60f6b5c7222cd298765fc756a0d8d441515a4926ec961f41e162098b015301a` |
| `D2VidTst/rsrc/1041/DIALOG-104.bin` | D2VidTst.exe | RT_DIALOG 104, language 1041 | `0x21C58` | 122 | `4d395e9a5287bcbde87579cb1bfb47bef70502538e394960ab70353db5de44d3` |
| `D2VidTst/rsrc/1041/DIALOG-105.bin` | D2VidTst.exe | RT_DIALOG 105, language 1041 | `0x21948` | 294 | `25961c05b3d523654cf422bff23f5040bf0d365cb8ce710e55c2300f23f27437` |
| `D2VidTst/rsrc/1041/STRING-1.bin` | D2VidTst.exe | RT_STRING 1, language 1041 | `0x2C9C0` | 1,450 | `c8f3bcab065a7badc32140c880b2511e78e980d9be93a8d01f9237bcf9458082` |
| `D2VidTst/rsrc/1041/STRING-2.bin` | D2VidTst.exe | RT_STRING 2, language 1041 | `0x2CF70` | 1,356 | `4d6270500e0838cad4ac0131e5368aa73e7ce429b1ccda7d1e2b4b47d88e3f95` |
| `D2VidTst/rsrc/1041/STRING-3.bin` | D2VidTst.exe | RT_STRING 3, language 1041 | `0x2D4C0` | 1,178 | `8b64c4a13e7a1ae9ecf1f2a0f05675d92c3e9431df7f8fd67333bb2b6e5357b6` |
| `D2VidTst/rsrc/1042/DIALOG-101.bin` | D2VidTst.exe | RT_DIALOG 101, language 1042 | `0x21DD0` | 228 | `391524b9020c2a76e8e8d0bf50415c79083a2d24312754e4c051962fc0d701c8` |
| `D2VidTst/rsrc/1042/DIALOG-102.bin` | D2VidTst.exe | RT_DIALOG 102, language 1042 | `0x21EB8` | 480 | `561ae5451ef593c6955f247ad40ff4b9feec47d8432757cb918de70511e72478` |
| `D2VidTst/rsrc/1042/DIALOG-104.bin` | D2VidTst.exe | RT_DIALOG 104, language 1042 | `0x22098` | 114 | `526074a74660b21596c5f29b534931add2749f3ac903119830b21f0a1d75a86b` |
| `D2VidTst/rsrc/1042/DIALOG-105.bin` | D2VidTst.exe | RT_DIALOG 105, language 1042 | `0x22110` | 286 | `70555b8a9d6d664d3e807276bbd33bc884b105cf9c799e68426640445a393444` |
| `D2VidTst/rsrc/1042/STRING-1.bin` | D2VidTst.exe | RT_STRING 1, language 1042 | `0x2D960` | 1,320 | `fd2154e721eebb291f710d0ef449a08eb2af2012ef99993318ba3d27c0eae911` |
| `D2VidTst/rsrc/1042/STRING-2.bin` | D2VidTst.exe | RT_STRING 2, language 1042 | `0x2DE88` | 1,200 | `5f330be629015dbbd8f9943e227a875af13526b6a50c193b46e035835068d307` |
| `D2VidTst/rsrc/1042/STRING-3.bin` | D2VidTst.exe | RT_STRING 3, language 1042 | `0x2E338` | 1,034 | `ab915152a96686626f860f2b63d58539cd0e355aba88979b5c28dec04598e287` |
| `D2VidTst/rsrc/1045/DIALOG-101.bin` | D2VidTst.exe | RT_DIALOG 101, language 1045 | `0x22F40` | 282 | `ebd064d52ba812eee13f96ed229cd914b91696e1245f9414bfffc997719aad0b` |
| `D2VidTst/rsrc/1045/DIALOG-102.bin` | D2VidTst.exe | RT_DIALOG 102, language 1045 | `0x23060` | 500 | `66004f837ed03ca99af21c45bb13d0504b2a54428ae9685a6f830572885f75b8` |
| `D2VidTst/rsrc/1045/DIALOG-104.bin` | D2VidTst.exe | RT_DIALOG 104, language 1045 | `0x23258` | 122 | `e7a590652438e970ba5361aeb3cdd29c1b5c1e6bb71feaa529f0a572831dba27` |
| `D2VidTst/rsrc/1045/DIALOG-105.bin` | D2VidTst.exe | RT_DIALOG 105, language 1045 | `0x232D8` | 328 | `ade74d7d843f2b293c660fa3e1bd9a0a5256a3339a00afb3bf51a32062bf5ad7` |
| `D2VidTst/rsrc/1045/STRING-1.bin` | D2VidTst.exe | RT_STRING 1, language 1045 | `0x2F180` | 2,438 | `52314e1c53d629ea00ff76f263276bf569487d41dac6d9ee6d74b9b5368cc531` |
| `D2VidTst/rsrc/1045/STRING-2.bin` | D2VidTst.exe | RT_STRING 2, language 1045 | `0x2FB08` | 2,740 | `88f474b20ac0beb502b6de7433962f11de5c25c39a9f930174eb1d9f517cfea2` |
| `D2VidTst/rsrc/1045/STRING-3.bin` | D2VidTst.exe | RT_STRING 3, language 1045 | `0x305C0` | 2,074 | `8b235dd5c7b4e272e015725921ca36b80fbe0ac3f33b3c205e3f13c937163c3b` |

## Added for 1.07

The Lord of Destruction 1.07 executables add the expansion icon. `DiabloII/rsrc/101.ico` is replaced (the table above lists the 1.00 - 1.06b icon; `DiabloII/rsrc/RT_ICON-*.bin` stay the 1.00 files, the 1.07 build reads only the .ico); `Game/rsrc/103.ico` is new.

| File | Source | Kind | RVA | Bytes | SHA-256 |
|---|---|---|---|---:|---|
| `DiabloII/rsrc/101.ico` | Diablo II.exe 1.07 | RT_GROUP_ICON 101 (RT_ICON 1 + 2) | `0x07B30` | 2,550 | `f0fd4d770e00f5d6dc16ab98e2c5c318f91297453027a9e360bd9757884fd972` |
| `Game/rsrc/103.ico` | Game.exe 1.07 | RT_GROUP_ICON 103 (RT_ICON 5 + 6) | `0x577E0` | 2,550 | `2ab6ef057937188ac210415c6ab467ab122c762310b1c458412abf3a7d0f6879` |
