# Changelog

## 1.4.1 — 2026-12-02
- 라이선스를 MIT 로 정했다. `LICENSE` 를 넣었다.

## 1.4.0 — 2026-12-02
- 플러그인 이름을 `radcns-writing-style` 으로 바꿨다. RADCNS 플러그인은 `radcns-<이름>` 으로 맞추기로 했다. 저장소 이름과 스킬 내용, 스킬 폴더 이름은 그대로다.
- 부르는 이름이 `/writing-style-skill:deliver` 에서 `/radcns-writing-style:deliver` 로, `writing-style-skill:writing-style` 에서 `radcns-writing-style:writing-style` 로 바뀌었다.
- 로컬 시험용 목록 이름도 `radcns-writing-style` 으로 바꿨다.

## 1.3.0 — 2026-12-01
- 플러그인 이름을 `writing-style-skill` 로 바꿨다(스킬만 든 플러그인은 이름 끝에 `-skill` 을 붙이는 규칙). 스킬 내용과 스킬 폴더 이름은 그대로다.
- deliver 를 부르는 이름이 `/writing-style:deliver` 에서 `/writing-style-skill:deliver` 로 바뀌었다.
- 이 저장소의 로컬 시험용 목록 이름을 `radcns-dev` 에서 `writing-style-skill` 로 바꿨다. 세트 목록(`radcns-dev`)과 이름이 겹치지 않게 하기 위해서다.

## 1.2.0 — 2026-10-13
- deliver 를 `A/A1 -> B/B1` 처럼 경로 쌍으로 부르게 바꿨다. repo 가 여러 개 모인 작업 폴더에서 바로 쓸 수 있고, 쉼표로 여러 쌍을 한 번에 넘길 수 있다. 같은 source 에서 같은 target 으로 가는 쌍은 한 번에 처리한다.
- 기준점을 source repo 와 경로 조합마다 따로 저장한다. 여러 source 를 한 납품 repo 에 넣어도 서로 덮어쓰지 않는다.
- repo 최상위를 통째로 옮기는 것도 된다.

## 1.1.0 — 2026-10-12
- 문체를 좀 더 부드럽게 바꿨다. 동료한테 설명하듯 쓰는 걸 기본 톤으로 두고, 주석도 명령조 대신 이유가 보이는 평서체로 쓰게 했다. 예시도 같이 손봤다.
- 커밋·주석·PR 설명 전부에서 아이콘, 이모지, gitmoji, 장식 기호를 쓰지 않는다는 규칙을 공통 항목으로 뺐다.
- `deliver` 스킬을 추가했다. 개발 repo 의 커밋을 하나씩 따라가며 납품용 repo 로 옮기고, 원래 메시지를 바탕으로 다시 쓴 메시지로 승인 후 커밋한다.

## 1.0.0 — 2026-09-22
- 첫 배포. commit-voice 와 comment-style 을 스킬 하나로 합쳤다.
