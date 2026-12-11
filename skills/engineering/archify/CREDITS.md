# Credits

이 스킬은 [tt-a1i](https://github.com/tt-a1i)가 만든 [`archify`](https://github.com/tt-a1i/archify) 저장소의 `archify/` 스킬 패키지를 그대로 들여온 것입니다. 원본은 릴리스 [`v3.3.5`](https://github.com/tt-a1i/archify/releases/tag/v3.3.5)(커밋 [`9045d28`](https://github.com/tt-a1i/archify/commit/9045d28), 2026-12-06)를 기준으로 가져왔습니다. 이전에는 커밋 `58ab0b9`(2026-10-10, 3.0.1)를 쓰고 있었습니다. `archify` 자체는 Cocoon AI의 `architecture-diagram-generator`(v1.0, MIT)를 바탕으로 만들어졌습니다.

업스트림은 이 스킬 패키지 말고도 웹사이트, 벤치마크, 테스트 스위트 등 훨씬 큰 저장소입니다. 이 저장소에는 다이어그램을 그리는 런타임에 필요한 부분만 가져왔습니다. 빼는 것은 다음과 같습니다.

- 모든 `test/` 폴더 (`modules/code-analysis/test/` 포함)
- 패키지 최상위의 `package.json`/`package-lock.json` (개발 의존성만 담음). `modules/code-analysis/package.json`은 ES 모듈 설정(`"type": "module"`)을 담고 있어 그대로 둡니다
- 검증기·브랜드 마크를 다시 만드는 빌드용 스크립트(`scripts/generate-validators.mjs`, `scripts/generate-brand-marks.mjs`). 그 결과물(`renderers/shared/generated-validators.mjs`, `renderers/shared/generated-brand-marks.mjs`)은 포함합니다

3.3부터 저장소 분석(`modules/code-analysis/`, 약 17MB의 번들 의존성 포함), 설명 페이지(`explainer/`), 단계별 안내·영상(`story/`), PR 분석(`pr/`)이 스킬 런타임에 들어와 함께 가져왔습니다.

가져온 파일은 [AGENTS.md](../../../AGENTS.md)의 "외부에서 가져온 콘텐츠" 규칙에 따라 원문(영어, em-dash 포함)을 그대로 유지하고 고치지 않습니다. 이 저장소에서 더한 것은 Codex용 메타데이터 `agents/openai.yaml`과 이 파일뿐입니다.

업스트림이 업데이트되면 다시 같은 방식으로 받아와야 합니다. `archify`는 자체 업데이트 알림 기능(`skill-release.json`, `scripts/check-update.mjs`)을 포함하고 있는데, 이 알림은 업스트림 자신의 배포 채널(`https://tt-a1i.github.io/archify/...`)을 가리키며 이 저장소의 복사본과는 무관합니다.

## 원본 라이선스

원본은 3.x 도중 **Apache License 2.0**으로 바뀌었습니다. 전문은 `LICENSE`, 저작권·출처 고지는 `NOTICE`에 그대로 들어 있습니다. 전환 전(커밋 `82c7e0f`까지)의 MIT 허락은 `LICENSE-MIT`에 남아 있고, 이전 릴리스(이 저장소가 예전에 들여온 3.0.1 포함)는 MIT 그대로입니다. Apache 2.0에 따라 이 복사본은 위 "빼는 것"만큼 원본과 다르며, 가져온 파일 자체는 수정하지 않았습니다.

`modules/code-analysis/`는 자체 `LICENSE`와 `NOTICE`를 함께 둡니다.

서드파티 구성 요소(폰트, 아이콘 세트, 번들 의존성 등)의 추가 출처는 `THIRD_PARTY_NOTICES.md`에 있습니다.
