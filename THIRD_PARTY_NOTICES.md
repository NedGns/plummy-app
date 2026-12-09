# Third-party notices

## Britfone 3.0.1 (RP pronunciation dictionary)
Used in `packages/core/src/rp/britfone-rp.json` (converted to Plummy house notation) and bundled into
the extension and the web app.
Source: https://github.com/JoseLlarena/Britfone. Copyright (c) 2017 Jose Llarena. MIT licence:

> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
> associated documentation files (the "Software"), to deal in the Software without restriction,
> including without limitation the rights to use, copy, modify, merge, publish, distribute,
> sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or
> substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
> NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
> NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES
> OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
> CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## misaki gb_gold and gb_silver (British English pronunciation lexicons)
Used in `packages/core/src/rp/misaki-gb-gold.json` and `misaki-gb-silver.json`, which the web app loads
on demand. Source: https://github.com/hexgrad/misaki (by hexgrad), files `misaki/data/gb_gold.json` and
`misaki/data/gb_silver.json` at commit fba1236595f2d2bf21d414ba6e57d25256afada3. Apache License 2.0 (full
text at the end of this file); the repository has no NOTICE file.
**Changed by Plummy:** converted from misaki's phoneme letters to Plummy's house RP notation (Britfone
style; stress moved to the start of the syllable), words Britfone already has removed, heteronyms reduced to
their default reading, and entries house notation can't write dropped (`tools/lexicon/build-misaki.mjs`).

## ts-fsrs 6.0.1 (spaced-repetition scheduler)
Bundled into the web app for Review. Source: https://github.com/open-spaced-repetition/ts-fsrs.
Copyright (c) 2026 Open Spaced Repetition. MIT licence:

> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
> associated documentation files (the "Software"), to deal in the Software without restriction,
> including without limitation the rights to use, copy, modify, merge, publish, distribute,
> sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or
> substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
> NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
> NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES
> OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
> CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## React, React DOM and scheduler 19; Workbox 7 (web app framework and offline service worker)
Bundled into the web app, each under the MIT licence, with the same permission notice as quoted for
Britfone and ts-fsrs above:
- React, React DOM, scheduler (https://github.com/facebook/react): Copyright (c) Meta Platforms, Inc. and
  affiliates.
- Workbox (https://github.com/GoogleChrome/workbox), the runtime in `sw.js` and `workbox-*.js`:
  Copyright 2018 Google LLC.
- Capacitor (`@capacitor/core`, `@capacitor/android`, `@capacitor/ios`; https://github.com/ionic-team/capacitor),
  in the Android and iOS shells only, not the web bundle: Copyright (c) 2017-present Drifty Co.

## pitchy 4.1.0 and fft.js 4.0.4 (pitch tracking in the Coach, Shadowing and tone shaping)
Bundled into the web app: pitchy finds the pitch of your voice with the McLeod pitch method, using fft.js. It also
measures the pitch of Kokoro and Piper phrases when Plummy puts a planned rise into them.
Both under the MIT licence, with the same permission notice as quoted for Britfone above:
- pitchy (https://github.com/ianprime0509/pitchy): Copyright 2018-2021 Ian Johnson.
- fft.js (https://github.com/indutny/fft.js): Copyright Fedor Indutny, 2017.

## qrcode-generator 2.0.4 (the QR code in Sync and backup)
Bundled into the web app, in a part loaded only when a QR code is shown. Source:
https://github.com/kazuhikoarase/qrcode-generator. Copyright (c) 2009 Kazuhiko Arase. MIT licence, with the
same permission notice as quoted for Britfone above (the package ships no licence file; its source files
state the MIT licence). The word "QR Code" is a registered trademark of DENSO WAVE INCORPORATED.

## @open-spaced-repetition/srs-kit 1.0.1 (used by ts-fsrs)
Bundled into the web app with ts-fsrs. Copyright (c) 2026, Open Spaced Repetition contributors.
BSD 3-Clause licence:

> Redistribution and use in source and binary forms, with or without modification, are permitted
> provided that the following conditions are met:
>
> 1. Redistributions of source code must retain the above copyright notice, this list of conditions and
>    the following disclaimer.
> 2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions
>    and the following disclaimer in the documentation and/or other materials provided with the
>    distribution.
> 3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse
>    or promote products derived from this software without specific prior written permission.
>
> THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED
> WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
> PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR
> ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
> LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
> INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR
> TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF
> ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## Ear-training clips (shipped in the web app, `apps/web/public/clips/`)
444 recorded word clips (MP3, 1.65 MB): the 74 minimal-pair words in six synthetic voices, made offline
(`tools/voices/`). **Changed by Plummy:** each word was synthesised with Piper, trimmed of silence,
levelled and encoded as MP3. Only voices that kept all five RP vowel contrasts apart in a formant check ship
(`tools/voices/check_clips.py`; results in PROGRESS.md).
- **Cori** (Piper `en_GB-cori-high`, by Bryce Beattie): trained on public-domain LibriVox recordings (model
  card: "License: public domain").
- **VCTK** speakers p225, p226, p228, p232 and p268 (Piper `en_GB-vctk-medium`): trained on the CSTR VCTK
  Corpus 0.92, Centre for Speech Technology Research, University of Edinburgh
  (https://doi.org/10.7488/ds/2645), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/);
  fine-tuned from Piper's hifi_tts_92 base model, trained on the Hi-Fi TTS dataset (CC BY 4.0).

Clips can only be made from the voices on `packages/core/src/ear/voice-allow-list.json`; those not shipped
now, if ever used, are credited as follows:
- **Kokoro** British voices `bf_*`, `bm_*` (hexgrad/Kokoro-82M): Apache-2.0.
- **Piper** voices (rhasspy/piper-voices), each under its dataset's licence; the medium voices are
  fine-tuned from a Hi-Fi TTS model (CC BY 4.0):
  - **Jenny (Dioco)** (`en_GB-jenny_dioco`): commercial use allowed with the credit "Jenny (Dioco)"
    (https://github.com/dioco-group/jenny-tts-dataset).
  - **Alba** (`en_GB-alba`): Edinburgh DataShare hdl.handle.net/10283/3270, CC BY 4.0.
  - **ARU** (`en_GB-aru`): ARU speech corpus (University of Liverpool), CC BY 4.0.
- Never the semaine voice (non-commercial licence) or alan (no licence): both are refused in code.
- The Piper runtime (piper-tts) is GPL-3.0, and eSpeak NG, which it uses to turn text into sounds, is
  GPL-3.0 too: neither is shipped. They run only on a developer's computer to render clips; only the audio
  ships, under the voices' licences above.

### The offline voice tool's Python packages (developer's computer only, never shipped)
`tools/voices/` runs in a local venv (`.venv-audio/`, git-ignored). Licences as declared in each installed
package's metadata (checked 2026-12-09): piper-tts 1.9.0 GPL-3.0-or-later; soundfile 0.14.0 BSD-3-Clause,
whose Windows wheel bundles libsndfile 1.2.2 (LGPL-2.1-or-later, with its MP3 encoder and decoder); numpy
2.5.5 BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0; onnxruntime 1.32.0 MIT; cffi 2.1.1 MIT-0;
pycparser 3.12 BSD-3-Clause; flatbuffers 25.12.19 Apache-2.0; packaging 26.4 Apache-2.0 OR BSD-2-Clause;
protobuf 7.36.2 BSD-3-Clause; pathvalidate 3.3.1 MIT; typing_extensions 4.16.0 PSF-2.0. None of their code
is in the app or the extension; the MP3 files they produce are the voices' audio, licensed as above.

## Kokoro-82M v1.0 and its British voices (downloaded on request, not shipped)
The web app's Kokoro voices (Voices and engines → Download) use the Kokoro-82M v1.0 model by hexgrad
(https://huggingface.co/hexgrad/Kokoro-82M), Apache License 2.0 (full text at the end of this file), in
the ONNX export by onnx-community (https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX-timestamped,
revision dd4401a9add81ac692d20e240d22ec9dda82cc29, file `onnx/model_quantized.onnx`, 8-bit quantised,
Apache-2.0), and the voice files `bf_emma`, `bf_isabella`, `bm_george` and `bm_fable` from the same
revision. The files are fetched from Hugging Face by the learner's browser, not shipped with Plummy.
Plummy's mapping from its RP notation to Kokoro's phoneme symbols (`packages/core/src/kokoro/`) is Plummy's
own; Kokoro's symbol set follows misaki (Apache-2.0, credited above). No eSpeak NG, phonemizer or kokoro-js
code is used.

## Plummy voice (Southern English, female): `en_GB-plummy_p268-medium` (not shipped; imported, or downloaded on request once hosted)
Plummy's own Piper voice is a **synthetic voice made from recordings of a real speaker**, VCTK speaker p268, a
woman from the South of England. It is not in the app bundle or this repository: the learner imports its `.zip`
in Voices and engines (docs/piper-voice.md), or, once it is hosted, downloads it there on request. Plummy
recognises it by its model's SHA-256 (`en_GB-plummy_p268-medium.onnx`, 63,516,050 bytes,
`dca188d5205233fa8d59dbbe4d49ee5e837dbc430d4f15b8e1fbc261d8fc987c`; pinned in
`packages/core/src/piper/plummy-voice.json`) and then shows this credit on Voices and engines and, in short, on Me:

- **Voice data:** CSTR VCTK Corpus (version 0.92), speaker p268. Yamagishi, Junichi; Veaux, Christophe; MacDonald,
  Kirsten (2019). University of Edinburgh, The Centre for Speech Technology Research (CSTR).
  https://doi.org/10.7488/ds/2645. Licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
- **Base model:** Piper `en_GB-cori-medium` (https://huggingface.co/datasets/rhasspy/piper-checkpoints), trained
  on the Hi-Fi Multi-Speaker English TTS Dataset, reader 92 (Cori Samuel; LibriVox public-domain recordings),
  Bakhturina, Lavrukhin, Ginsburg and Zhang, NVIDIA Corporation, https://www.openslr.org/109/. CC BY 4.0.
- **Changes:** the p268 recordings were trimmed, resampled to 22.05 kHz and used to fine-tune the base model
  (2,000 epochs) into this voice.
- **Training tools:** piper-tts 1.9.0 (GPL-3.0-or-later) and the eSpeak NG it bundles (GPL-3.0), used offline on a
  training machine to train the voice and, on a developer's computer, to compare Plummy's symbols with eSpeak's
  (`tools/voices/piper-kit/`). Neither is shipped or needed at runtime: Plummy drives the voice with its own code.
- The voice's own model card, attribution and its base model's card are kept in `docs/voices/plummy_p268/`.

## Other Piper voices the learner imports (not shipped)
Voices and engines can read with any Piper voice the learner brings: a `.onnx` model with its `.onnx.json`, or the
`.zip` they come in (docs/piper-voice.md). The files go from the learner's own disk into this browser's storage and
are never uploaded. Each voice stays under its own licence: Plummy keeps the model card, attribution and licence
files that come with it, and shows them under "Credits and licence that came with it".

The code is Plummy's own, with no Piper, piper-tts, eSpeak NG or phonemizer code. That covers turning Plummy's
sounds into a voice's symbols, framing them as Piper expects, the config checks, the fingerprint check, the
download, and the phrase-by-phrase playback (`packages/core/src/piper/`, `apps/web/src/lib/piper*.ts`). The `.zip`
reader (`apps/web/src/lib/zip.ts`) is Plummy's own too; it inflates with the browser's DecompressionStream (no
dependency). The voice kit's scripts (`tools/voices/piper-kit/`) are Plummy's own and not shipped.

## ONNX Runtime Web 1.31.1 (runs Kokoro and imported Piper voices in the web app)
`onnxruntime-web` and `onnxruntime-common`, bundled into the web app in the parts loaded only when Kokoro or a
Piper voice starts, with ONNX Runtime's WebAssembly builds (`ort-wasm-simd-threaded*.wasm`). Source:
https://github.com/microsoft/onnxruntime (tag v1.31.1). Copyright (c) Microsoft Corporation. MIT licence,
with the same permission notice as quoted for Britfone above. (The npm package's other dependencies,
flatbuffers, protobufjs, long, guid-typescript and platform, serve its WebGL build, which Plummy doesn't
use, and are not in the bundle.)
The WebAssembly is compiled from ONNX Runtime together with libraries listed in its ThirdPartyNotices.txt
(https://github.com/microsoft/onnxruntime/blob/v1.31.1/ThirdPartyNotices.txt, which covers every ONNX Runtime
build and applies here), all under permissive licences (MIT, BSD, Apache-2.0, Boost, zlib and similar),
except Eigen, which is under the Mozilla Public License 2.0: Eigen's source code is available at
https://gitlab.com/libeigen/eigen. None is under the GPL, LGPL or AGPL (Mbed TLS, dual-licensed, is used
under Apache-2.0).

## Fraunces (typeface)
Used by the Chrome extension (`apps/extension/static/fonts`) and the web app (`apps/web/public/fonts`,
the same two subset files). Copyright 2020 The Fraunces Project Authors
(https://github.com/undercasetype/Fraunces). SIL Open Font License 1.1; the full licence ships next to
the font files as `fonts/OFL.txt` in both.

## Apache License 2.0 (full text, for misaki and the Kokoro voices)
```
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS
```
