# SlipPact Third-Party Notices

This file is the repository-root mirror of the app's offline copyright viewer.
It is aligned field-for-field with the KMP single source of truth
`SlipPactCopyrightCatalog` and `SlipPactLicenseTexts` in
`shared/src/commonMain/kotlin/com/chris/slippact/shared/ui/legal/`, which Android
and iOS (`import Shared`) read directly. Support: `aomeios.support@gmail.com`.
License pages: <https://aomeios.github.io/slippact-support/en/licenses.html> <https://aomeios.github.io/slippact-support/zh/licenses.html> <https://aomeios.github.io/slippact-support/ja/licenses.html>.

## 1. First-Party Copyright, Procedural Artwork/Audio & Open Backup Format (`SLIPBK01`)

Copyright (c) 2026 SlipPact (AomeiOS). All rights reserved.

- Support: `aomeios.support@gmail.com`. App Store Connect copyright field: `2026 SlipPact`.
- Procedural artwork: `tools/generate_brand_icons.py` (pure Python standard library, deterministic `4x4 SSAA` signed-distance-field mathematics) generates `AppIcon-1024.png`, `ic_brand_vault_mark.xml`, the SwiftUI `BrandVaultMarkView`, `icon.png` and `favicon.png`. Every brand icon is originally generated locally by mathematics; no third-party artwork is sampled, traced or embedded.
- Procedural audio: preview and tutorial AAC audio is synthesized purely mathematically (sine-wave synthesis) on this machine. No copyrighted recording is sampled, and no cloud AI generation or watermark is involved.
- Open backup format: `.slippactbak` (`SLIPBK01`) is a public offline format using `PBKDF2-HMAC-SHA256` with 1,200,000 iterations plus `AES-256-GCM` with a 60-byte header used as AAD. The encrypted file stays user-held; no cloud copy is made.

## 2. Public Statutory Consumer Rules, Open Standards & Platform/Retailer Trademarks Disclaimer

- Statutory consumer rules are referenced and implemented from public law only: Taiwan Consumer Protection Act Article 19 and Civil Code Article 122 (consumer withdrawal / rescission), and Japan's Act on Specified Commercial Transactions. SlipPact does not reproduce protected publisher commentary on these rules.
- Open standards are implemented clean-room from their public specifications: the Taiwan Ministry of Finance electronic-invoice QR Code public specification (implemented by `TwEInvoiceQrParser`), IETF RFC 5545 (`.ics` calendar export), and ISO 4217 currency codes.
- Platform trademarks: Apple and Google marks belong to their respective owners (Apple Inc. / Google LLC). Retailer names in `RetailReturnPresetCatalog` built-in return / price-drop reference presets (`Apple`, `Best Buy`, `Amazon`, `Target`, `Costco`, `Rakuten`, `K's Denki`, `Shopee`, `Coupang`) are used descriptively (nominative fair use) to identify the merchant a preset refers to. No affiliation, endorsement or sponsorship by any named retailer or platform owner is claimed or implied.

## 3. Third-Party & Open-Source Component Attributions

Only the seven actually linked component groups below are attributed; nothing unlinked is listed. SlipPact directly links no copyleft-licensed library: embedded items that travel with permissive or file-level licenses (including the ML Kit native pipeline noted in `google_mlkit_ocr`) are distributed under their permissive or file-level terms, and compiler runtime headers are used solely under the GCC Runtime Library Exception / SGI STL Exception documented in Section 4.

### `kotlin_kmp` — Kotlin Standard Library & Kotlin Multiplatform (KMP) Runtime

- Platforms: `Android & iOS`
- Coordinates / frameworks: `org.jetbrains.kotlin:kotlin-stdlib:2.2.10, kotlinx-coroutines:1.10.2, kotlinx-serialization:1.8.1, kotlinx-datetime:0.6.2, kotlinx-atomicfu, org.jetbrains:annotations:23.0.0`
- Copyright (c) 2010-2026 JetBrains s.r.o. and Kotlin Programming Language contributors.
- License: Apache License, Version 2.0

### `androidx_jetpack_room` — Android Jetpack, Jetpack Compose, Material 3, Room KMP & Bundled SQLite

- Platforms: `Android & iOS`
- Coordinates / frameworks: `androidx.room:room-runtime:2.8.4, androidx.sqlite:sqlite-bundled:2.6.2 (libsqliteJni.so), Compose BOM 2026.02.01, androidx.compose.material3:material3, androidx.navigation:navigation-compose:2.9.5, androidx.biometric:biometric:1.1.0, androidx.activity:activity-compose:1.8.0, androidx.core:core-ktx, androidx.lifecycle, androidx.savedstate, androidx.window, androidx.profileinstaller, androidx.graphics:graphics-path (libandroidx.graphics.path.so)`
- Copyright (c) The Android Open Source Project / Google LLC.
- License: Apache License, Version 2.0

### `sqlcipher_sqlite` — SQLCipher Community Edition, AOSP SQLite Bindings & Cryptographic Providers

- Platforms: `Android & iOS`
- Coordinates / frameworks: `Android: net.zetetic:sqlcipher-android:4.14.1 (libsqlcipher.so) & net.zetetic.database.* AOSP bindings; iOS: pinned SQLCipher 4.14.0 (commit 778ab890cfc30c3631212dcceb0295498abdcd3e, slippact_sqlite3_* prefix, -DSQLCIPHER_CRYPTO_CC=1 CommonCrypto); SQLite Database Engine; OpenSSL (libcrypto) / LibTomCrypt`
- Copyright (c) 2008-2026, ZETETIC LLC; The Android Open Source Project; The OpenSSL Project Authors; SQLite & LibTomCrypt Public Domain
- License: BSD 3-Clause License / Apache License 2.0 / Public Domain

### `zxing_core` — ZXing ("Zebra Crossing") Barcode Image Processing Core

- Platforms: `Android`
- Coordinates / frameworks: `com.google.zxing:core:3.5.3`
- Copyright (c) 2007-2024 ZXing authors.
- License: Apache License, Version 2.0

### `google_mlkit_ocr` — Google ML Kit Bundled On-Device Text Recognition v2 (100% Offline)

- Platforms: `Android`
- Coordinates / frameworks: `com.google.mlkit:text-recognition:16.0.1, text-recognition-chinese:16.0.1, text-recognition-japanese:16.0.1, text-recognition-bundled-common:17.0.0 (libmlkit_google_ocr_pipeline.so), vision-common:17.3.0, vision-interfaces:16.3.0, common:18.11.0, com.google.android.odml:image:1.0.0-beta1`
- Copyright (c) Google LLC and embedded open-source OCR runtime contributors.
- License: Android SDK License Agreement & Embedded Permissive/File-Level OSS Licenses
- Upstream notice: Embedded native OCR pipeline (libmlkit_google_ocr_pipeline.so) includes TensorFlow Lite / tf_runtime, Abseil, FlatBuffers, MediaPipe, OpenCV, Ruy, Gemmlowp, Highway, KleidiAI (Apache-2.0); Leptonica, XNNPACK, RE2, Darts-clone, MeCab, cpuinfo, pthreadpool, libwebp, libyuv, xxhash (BSD); ICU4C, libjpeg-turbo, BoringSSL, Brotli, Zstandard, LibTIFF, giflib (MIT/ICU); zlib & libpng (Zlib/PNG); Eigen 3 & Mozilla Public Suffix List (MPL-2.0); LLVM (Apache-2.0 with LLVM Exceptions); and GCC/STL runtime headers (GPLv3 with GCC Runtime Library Exception).

### `google_play_billing` — Google Play Billing Library & Transitive Client / Annotation Modules

- Platforms: `Android`
- Coordinates / frameworks: `com.android.billingclient:billing & billing-ktx:8.3.0, play-services-base:18.5.0 / basement:18.9.0 / tasks:18.2.0, com.google.android.datatransport:3.0.0/3.1.8, firebase-encoders, com.google.guava:listenablefuture:1.0, jakarta.inject:jakarta.inject-api, javax.inject:1, org.jspecify:jspecify:1.0.0, com.google.code.findbugs:jsr305, Protocol Buffers Java Runtime, Animal Sniffer & Checker Framework Annotations`
- Copyright (c) Google LLC; Eclipse Jakarta Dependency Injection project; The JSpecify Authors; Kohsuke Kawaguchi.
- License: Android SDK License Agreement / Apache License 2.0 / BSD 3-Clause / MIT
- Upstream notice: This content includes jakarta.inject-api produced and maintained by the Eclipse Jakarta Dependency Injection project (https://projects.eclipse.org/projects/ee4j.atinject).

### `apple_ios_sdk` — Apple iOS System SDK Frameworks

- Platforms: `iOS (Main App & Share Extension)`
- Coordinates / frameworks: `SwiftUI, UIKit, Vision, PDFKit, CoreImage, CoreGraphics, ImageIO, PhotosUI, UniformTypeIdentifiers, Security (Keychain & CommonCrypto), CryptoKit, LocalAuthentication, StoreKit, UserNotifications, BackgroundTasks, AVFoundation`
- Copyright (c) Apple Inc.
- License: Apple Xcode SDK License & Apple Standard EULA
- Upstream notice: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/

## 4. Full Official English License Texts

The six documents below reproduce the complete official English texts shipped offline in `SlipPactLicenseTexts.ALL_DOCUMENTS`.

### `sqlcipher_bsd3` — SQLCipher BSD 3-Clause License

```text
Copyright (c) 2008-2026, ZETETIC LLC All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### `protobuf_bsd3` — Protocol Buffers BSD 3-Clause License

```text
Copyright (c) 2008, Google Inc. All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

3. Neither the name of Google Inc. nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY GOOGLE INC. ``AS IS'' AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL GOOGLE INC. OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### `sqlite_libtomcrypt_pd` — SQLite Database Engine & LibTomCrypt — Public Domain

```text
SQLite Database Engine — Public Domain Source: https://www.sqlite.org/copyright.html The author disclaims copyright in this software. SQLite is in the public domain: anyone is free to copy it, change it, and redistribute it in any way, for any purpose, commercial or non-commercial, with or without attribution. The authoritative statement is maintained at https://www.sqlite.org/copyright.html.

LibTomCrypt — Public Domain (Tom St Denis / Unlicense) LibTomCrypt, originally written by Tom St Denis, is released into the public domain under the terms of the Unlicense (https://unlicense.org/): this is free and unencumbered software released into the public domain. Anyone is free to copy, modify, publish, use, compile, sell, or distribute this software, either in source code form or as a compiled binary, for any purpose, commercial or non-commercial, and by any means, without attribution. In jurisdictions that recognize copyright law, the author or authors of this software dedicate any and all copyright interest in the software to the public domain. The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement. In no event shall the authors be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the software or the use or other dealings in the software. For more information, please refer to <https://unlicense.org/>
```

### `mit_annotations` — MIT License — Animal Sniffer & Checker Framework Annotations

```text
The MIT License (MIT) Copyright (c) 2008 Kohsuke Kawaguchi and codehaus.org Copyright (c) Checker Framework Annotations contributors.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

### `mlkit_native_runtime_notices` — Google ML Kit Bundled Native OCR Pipeline — Runtime Notices

```text
Google ML Kit Bundled On-Device Text Recognition v2 ships the native library libmlkit_google_ocr_pipeline.so, which embeds open-source runtime components under the licenses classified below. This document is the file-level notice summary for that embedded pipeline; SlipPact links no copyleft-licensed library directly.

Apache License, Version 2.0 components: TensorFlow Lite / tf_runtime, Abseil, FlatBuffers, MediaPipe, OpenCV, Ruy, Gemmlowp, Highway, KleidiAI.

BSD license family components: Leptonica, XNNPACK, RE2, Darts-clone, MeCab, cpuinfo, pthreadpool, libwebp, libyuv, xxhash.

MIT / ICU license family components: ICU4C, libjpeg-turbo, BoringSSL, Brotli, Zstandard, LibTIFF, giflib.

Zlib / libpng license components: zlib and libpng. Copyright (C) 1995-2024 Jean-loup Gailly and Mark Adler; Copyright (C) 1995-2024 the libpng contributors. This software is provided 'as-is', without any express or implied warranty. In no event will the authors be held liable for any damages arising from the use of this software. Permission is granted to anyone to use this software for any purpose, including commercial applications, and to alter it and redistribute it freely, subject to the following restrictions: (1) The origin of this software must not be misrepresented; you must not claim that you wrote the original software. (2) Altered source versions must be plainly marked as such, and must not be misrepresented as being the original software. (3) This notice may not be removed or altered from any source distribution.

Mozilla Public License Version 2.0 components (file-level): Eigen 3 and the Mozilla Public Suffix List (mozilla_psl). License text: http://www.mozilla.org/MPL/2.0/ . File-level open-source mirrors are published at https://eigen.googlesource.com/mirror/ (eigen) and the corresponding public-suffix-list mirror; under MPL-2.0, only the covered files are copyleft, while binaries produced from them may be distributed under separate terms provided the covered source remains available under MPL-2.0 as documented at the mirror.

Compiler runtime exceptions (non-copyleft): LLVM components are provided under the Apache License, Version 2.0 with LLVM Exceptions (Apache-2.0 WITH LLVM-exception). GCC/STL runtime headers are provided under the GCC Runtime Library Exception v3.1 / SGI STL Exception, which expressly permits linking executables that incorporate the runtime without subjecting the linked work to the GPL; SlipPact therefore links no copyleft library directly through these headers.
```

### `apache_2_0` — Apache License, Version 2.0 (January 2004)

```text
Apache License Version 2.0, January 2004 http://www.apache.org/licenses/

TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

1. Definitions.

"License" shall mean the terms and conditions for use, reproduction, and distribution as defined by Sections 1 through 9 of this document. "Licensor" shall mean the copyright owner or entity authorized by the copyright owner that is granting the License. "Legal Entity" shall mean the union of the acting entity and all other entities that control, are controlled by, or are under common control with that entity. For the purposes of this definition, "control" means (i) the power, direct or indirect, to cause the direction or management of such entity, whether by contract or otherwise, or (ii) ownership of fifty percent (50%) or more of the outstanding shares, or (iii) beneficial ownership of such entity. "You" (or "Your") shall mean an individual or Legal Entity exercising permissions granted by this License. "Source" form shall mean the preferred form for making modifications, including but not limited to software source code, documentation source, and configuration files. "Object" form shall mean any form resulting from mechanical transformation or translation of a Source form, including but not limited to compiled object code, generated documentation, and conversions to other media types. "Work" shall mean the work of authorship, whether in Source or Object form, made available under the License, as indicated by a copyright notice that is included in or attached to the work (an example is provided in the Appendix below). "Derivative Works" shall mean any work, whether in Source or Object form, that is based on (or derived from) the Work and for which the editorial revisions, annotations, elaborations, or other modifications represent, as a whole, an original work of authorship. For the purposes of this License, Derivative Works shall not include works that remain separable from, or merely link (or bind by name) to the interfaces of, the Work and Derivative Works thereof. "Contribution" shall mean any work of authorship, including the original version of the Work and any modifications or additions to that Work or Derivative Works thereof, that is intentionally submitted to Licensor for inclusion in the Work by the copyright owner or by an individual or Legal Entity authorized to submit on behalf of the copyright owner. For the purposes of this definition, "submitted" means any form of electronic, verbal, or written communication sent to the Licensor or its representatives, including but not limited to communication on electronic mailing lists, source code control systems, and issue tracking systems that are managed by, or on behalf of, the Licensor for the purpose of discussing and improving the Work, but excluding communication that is conspicuously marked or otherwise designated in writing by the copyright owner as "Not a Contribution." "Contributor" shall mean Licensor and any individual or Legal Entity on behalf of whom a Contribution has been received by Licensor and subsequently incorporated within the Work.

2. Grant of Copyright License. Subject to the terms and conditions of this License, each Contributor hereby grants to You a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable copyright license to reproduce, prepare Derivative Works of, publicly display, publicly perform, sublicense, and distribute the Work and such Derivative Works in Source or Object form.

3. Grant of Patent License. Subject to the terms and conditions of this License, each Contributor hereby grants to You a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable (except as stated in this section) patent license to make, have made, use, offer to sell, sell, import, and otherwise transfer the Work, where such license applies only to those patent claims licensable by such Contributor that are necessarily infringed by their Contribution(s) alone or by combination of their Contribution(s) with the Work to which such Contribution(s) was submitted. If You institute patent litigation against any entity (including a cross-claim or counterclaim in a lawsuit) alleging that the Work or a Contribution incorporated within the Work constitutes direct or contributory patent infringement, then any patent licenses granted to You under this License for that Work shall terminate as of the date such litigation is filed.

4. Redistribution. You may reproduce and distribute copies of the Work or Derivative Works thereof in any medium, with or without modifications, and in Source or Object form, provided that You meet the following conditions:

(a) You must give any other recipients of the Work or Derivative Works a copy of this License; and

(b) You must cause any modified files to carry prominent notices stating that You changed the files; and

(c) You must retain, in the Source form of any Derivative Works that You distribute, all copyright, patent, trademark, and attribution notices from the Source form of the Work, excluding those notices that do not pertain to any part of the Derivative Works; and

(d) If the Work includes a "NOTICE" text file as part of its distribution, then any Derivative Works that You distribute must include a readable copy of the attribution notices contained within such NOTICE file, excluding those notices that do not pertain to any part of the Derivative Works, in at least one of the following places: within a NOTICE text file distributed as part of the Derivative Works; within the Source form or documentation, if provided along with the Derivative Works; or, within a display generated by the Derivative Works, if and wherever such third-party notices normally appear. The contents of the NOTICE file are for informational purposes only and do not modify the License. You may add Your own attribution notices within Derivative Works that You distribute, alongside or as an addendum to the NOTICE text from the Work, provided that such additional attribution notices cannot be construed as modifying the License.

You may add Your own copyright statement to Your modifications and may provide additional or different license terms and conditions for use, reproduction, or distribution of Your modifications, or for any such Derivative Works as a whole, provided Your use, reproduction, and distribution of the Work otherwise complies with the conditions stated in this License.

5. Submission of Contributions. Unless You explicitly state otherwise, any Contribution intentionally submitted for inclusion in the Work by You to the Licensor shall be under the terms and conditions of this License, without any additional terms or conditions. Notwithstanding the above, nothing herein shall supersede or modify the terms of any separate license agreement you may have executed with Licensor regarding such Contributions.

6. Trademarks. This License does not grant permission to use the trade names, trademarks, service marks, or product names of the Licensor, except as required for reasonable and customary use in describing the origin of the Work and reproducing the content of the NOTICE file.

7. Disclaimer of Warranty. Unless required by applicable law or agreed to in writing, Licensor provides the Work (and each Contributor provides its Contributions) on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied, including, without limitation, any warranties or conditions of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A PARTICULAR PURPOSE. You are solely responsible for determining the appropriateness of using or redistributing the Work and assume any risks associated with Your exercise of permissions under this License.

8. Limitation of Liability. In no event and under no legal theory, whether in tort (including negligence), contract, or otherwise, unless required by applicable law (such as deliberate and grossly negligent acts) or agreed to in writing, shall any Contributor be liable to You for damages, including any direct, indirect, special, incidental, or consequential damages of any character arising as a result of this License or out of the use or inability to use the Work (including but not limited to damages for loss of goodwill, work stoppage, computer failure or malfunction, or any and all other commercial damages or losses), even if such Contributor has been advised of the possibility of such damages.

9. Accepting Warranty or Additional Liability. While redistributing the Work or Derivative Works thereof, You may choose to offer, and charge a fee for, acceptance of support, warranty, indemnity, or other liability obligations and/or rights consistent with this License. However, in accepting such obligations, You may act only on Your own behalf and on Your sole responsibility, not on behalf of any other Contributor, and only if You agree to indemnify, defend, and hold each Contributor harmless for any liability incurred by, or claims asserted against, such Contributor by reason of your accepting any such warranty or additional liability.

END OF TERMS AND CONDITIONS

APPENDIX: How to apply the Apache License to your work.

To apply the Apache License to your work, attach the following boilerplate notice, with the fields enclosed by brackets "[]" replaced with your own identifying information. (Don't include the brackets!) The text should be enclosed in the appropriate comment syntax for the file format. We also recommend that a file or class name and description of purpose be included on the same "printed page" as the copyright notice for easier identification within third-party archives.

Copyright [yyyy] [name of copyright owner]

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.
```
