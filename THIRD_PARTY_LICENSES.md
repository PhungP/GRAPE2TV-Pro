# Third-party licenses

This project is © 2026 Phan Kim Phụng, all rights reserved (see [LICENSE](LICENSE)). That license covers only the
project's own code. The third-party components below keep their own copyright and license; they are **not** covered
by the project's LICENSE. This list is a good-faith summary and may not name every transitive dependency; run
`./gradlew app:dependencies` (Android) or `npm ls` (web) for the exact tree.

| Component | License | Copyright holder |
|---|---|---|
| React 18.3.1, ReactDOM (and scheduler) — bundled in app/src/main/assets/web | MIT (see below) | Facebook, Inc. and its affiliates |
| lucide-react 0.383.0 — bundled icons | ISC, with portions MIT (see below) | Lucide Contributors; portions Cole Bemis (Feather) |
| Tailwind CSS 3.4.4 — build-time, generated CSS only | MIT | Tailwind Labs, Inc. |
| Vite, TypeScript and other build tools (not distributed) | MIT / Apache-2.0 | Respective authors |
| AndroidX core-ktx, webkit; Kotlin standard library | Apache-2.0 | The Android Open Source Project / Google; JetBrains s.r.o. |
| Gradle Wrapper | Apache-2.0 | Gradle, Inc. |

Apache-2.0: full text in [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt). Licensed under the Apache License, Version 2.0; you may not use these files except in compliance with the License. Software is distributed on an "AS IS" BASIS, without warranties or conditions of any kind.

## MIT (React, Tailwind CSS)

```
MIT License

Copyright (c) Facebook, Inc. and its affiliates (React); Tailwind Labs, Inc. (Tailwind CSS)

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit
persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## ISC (lucide-react) and MIT (portions from Feather)

```
ISC License

Copyright (c) 2022 Lucide Contributors

Permission to use, copy, modify, and/or distribute this software for any purpose with or without fee is hereby
granted, provided that the above copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF
THIS SOFTWARE.

Portions of Lucide derive from Feather and are under the MIT License, Copyright (c) 2013-2022 Cole Bemis.
```

## External services (not bundled)

The app calls the services below over the network. No code or data from them is bundled; use is subject to each
provider's own terms, and API keys are supplied by the user where required.

- Open-Meteo (weather)
- Bing daily image, picsum.photos (wallpapers)
