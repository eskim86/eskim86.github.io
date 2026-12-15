---
layout: page
title: Software Supply Chain Security
description: "Finding unwelcome dependencies: malicious packages in npm, PyPI and RubyGems"
importance: 1
---

Attackers publish malicious packages to open-source registries and leave the installation to developers. I build pipelines that use static analysis to establish what a package does and large language models to judge whether its behaviour is malicious.

- **Fine-Tuning Large Language Models for Malicious Package Detection**, AICompS 2025, [Best Regular Paper Award](https://aicomps2025.conferenceservice.jp/award)
- Malicious packages found along the way are reported and recorded in the [OSV](https://osv.dev/) database, for example [MAL-2026-17804](https://osv.dev/vulnerability/MAL-2026-17804).
