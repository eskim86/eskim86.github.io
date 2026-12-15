---
layout: page
title: Cryptographic API Misuse in Android
title_ko: Android 암호 API 오용
description: "Static analysis for detecting cryptographic API misuse in Android apps"
description_ko: "Android 앱의 암호 API 오용을 탐지하는 정적 분석"
img: assets/img/publication_preview/anim_ccadroid.mp4
importance: 6
---

<div class="i18n-en" markdown="1">

Android apps often use cryptographic APIs incorrectly, which can leave them open to attack. CCA-Droid is a static analysis tool that detects API misuse related to chosen-ciphertext and chosen-plaintext attacks. It analyzed 96.4% of 16,284 real-world Android apps and found cryptographic vulnerabilities in 12,678 of them.

- **CCA-Droid: Context-Aware Cryptographic API Misuse Detection in Android Apps**, ASIA CCS 2026 ([DOI](https://doi.org/10.1145/3779208.3807487), [code](https://github.com/minwooklee/CCA-Droid))

</div>

<div class="i18n-ko" lang="ko" markdown="1">

Android 앱에서는 암호 API를 잘못 사용해 보안 취약점이 생기는 경우가 많습니다. CCA-Droid는 선택 암호문 공격과 선택 평문 공격으로 이어질 수 있는 암호 API 오용을 탐지하는 정적 분석 도구입니다. 실제 Android 앱 16,284개 중 96.4%를 분석했으며, 그중 12,678개에서 암호 관련 취약점을 발견했습니다.

- **CCA-Droid: Context-Aware Cryptographic API Misuse Detection in Android Apps**, ASIA CCS 2026 ([DOI](https://doi.org/10.1145/3779208.3807487), [코드](https://github.com/minwooklee/CCA-Droid))

</div>
