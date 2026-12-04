---
layout: post
title: "AI가 자기 하네스를 고치면 CTF를 더 잘 풀까? - RRSI 자기개선 벤치마킹"
date: 2026-12-04 14:00:00 +0900
categories: [tech-docs]
description: "RRSI를 InterCode-CTF에 붙여서 하네스 자기개선 효과를 측정해 본 기록"
permalink: /tech-docs/rrsi-ctf-benchmark/
---

CyKor 리버싱 강의자료 「About LLM」의 하네스 엔지니어링 파트를 보다가 든 생각이 있다. 같은 모델이라도 하네스에 따라 성능이 크게 달라진다는데(강의의 PwnAgent 사례는 전문가 지식만 넣어서 pwn 66문제 중 22개에서 41개로 올랐다), 그 하네스를 사람이 아니라 AI가 스스로 고치게 하면 보안 문제 해결률이 진짜 오를까?

그래서 모델은 그대로 두고 그 모델을 감싸는 하네스(프롬프트, 제어 루프, 설정)만 AI가 고치게 하는 RRSI(Regularized Recursive Self-Improvement)를 CTF 벤치마크에 붙여서 돌려 봤다. 결과부터 말하면 숫자는 올랐는데, 이게 진짜 개선인지는 생각보다 확신하기 어려웠다.

## 하네스와 RRSI

하네스는 LLM이 일을 더 잘하게 감싸는 시스템 전체다. 입력과 메모리 → LLM → 도구 실행 → 검증. 평가는 강의에서 말한 원칙대로 했다. 베이스라인을 정하고, 한 번에 하나씩 바꾸고, 같은 문제로, 품질/비용/시간을 비교한다.

후보는 RRSI랑 Harness² 두 개였다. Harness²는 별도 정답 검증기 없이 돌아가게 설계됐고 커스텀 벤치마크 인터페이스 문서가 없어서, CTF처럼 플래그로 정답 판정이 되는 과제에는 RRSI가 더 맞았다. RRSI는 채택한 하네스를 git 커밋으로 남기고 판정 근거도 `history.jsonl`에 기록해 줘서, 성능이 안 올라도 결과를 객관적으로 보여 주기 좋았다.

RRSI 한 라운드는 이렇게 돈다.

1. 현재 하네스로 문제를 풀고 실패 기록을 모은다.
2. Analyst가 실패 패턴을 요약한다. (예: `inefficient_exploratory_search`)
3. Proposer가 작은 수정안을 만든다. 라운드별 수정 개수 상한은 3에서 1로 점점 줄어든다.
4. Critic이 문제 ID나 정답 플래그를 하네스에 박아 넣는 꼼수가 없는지 검사한다.
5. 후보 A, B를 같은 문제로 평가하고 게이트를 통과하면 채택한다. 점수가 잡음 범위(δ=0.05) 이상 오르면 토큰 증가가 허용 범위 안일 때만 채택하고, 잡음 범위 안이면 비용이 줄었을 때만 채택한다.

## 실험 환경

**벤치마크.** InterCode-CTF(picoCTF 100문제)에서 `nc`나 URL처럼 네트워크가 필요한 문제를 빼고 77문제를 남겼다. 시드 0으로 진화셋 20문제, 검증셋 15문제로 나눴다. 진화셋은 하네스를 고칠 때 쓰고, 검증셋은 탐색에 전혀 안 쓰고 마지막 비교에만 쓴다. 채점은 플래그 완전 일치, 1회 제출.

**샌드박스.** WSL2 Ubuntu 24.04 + bubblewrap. 네트워크를 끊고 문제 파일만 `/ctf`에 마운트하고, 명령마다 새 bash에 타임아웃을 건다. 원래 Docker를 쓰려 했는데 Docker Desktop이 계속 멈춰서 bwrap으로 바꿨더니 훨씬 가볍고 빨랐다.

**모델.** 문제 푸는 모델은 `gemini-3.5-flash-lite`(무료 티어)로 고정했다. 하네스를 고치는 쪽(analyst/proposer/critic)도 무료 모델을 돌려 썼는데, 상위 모델은 하루 20회 제한이랑 503 과부하 때문에 실제로는 대부분 `gemini-3.1-flash-lite`가 맡았다. 원래 RRSI는 Claude Opus를 쓰게 되어 있어서 `llm.py`를 OpenAI 호환 클라이언트로 바꿨다.

**기본 하네스 H0.** 최대 20스텝 루프에 매 턴 "생각 + bash 명령 하나" 또는 "SUBMIT: 플래그". 관측은 앞뒤 4000자로 자르고 남은 스텝 수를 보여 준다.

## 결과

### 진화셋 (20문제, 문제당 1회)

| 하네스 | 해결률 | 시도당 토큰 | 평균 시간 | 판정 |
|---|---|---|---|---|
| H0 | 70% (14) | 24,521 | 155.8s | 베이스라인 |
| r0A | 75% (15) | 21,021 | 144.5s | B에 밀림 |
| r0B → H1 | 80% (16) | 20,598 | 168.8s | 채택 |
| r1A | 70% (14) | 20,164 | 124.4s | 기각 |
| r1B | 70% (14) | 25,729 | - | 기각 |
| r2A | 85% (17) | 24,150 | 164.5s | 기각 (비용) |
| r2B → 최종 | 85% (17) | 18,076 | 132.6s | 채택 |

![진화셋 해결률과 토큰 추이](/assets/img/rrsi/trajectory.png)

70%에서 85%로, 토큰은 26% 줄었다.

문제별로 보면 20문제 중 12문제는 어떤 하네스든 항상 풀고 3문제는 어떤 하네스로도 못 풀었다. 승패는 사실상 다섯 문제(ic002, ic017, ic022, ic061, ic072)에서 갈렸다. ic022는 하네스랑 상관없이 풀렸다 안 풀렸다 해서 운 영향이 크다. 반면 ic061은 H0만 실패하고 이후 모든 하네스가 풀었다. H0는 7만 토큰을 쓰고 실패했는데 r0B는 1.7천 토큰에 풀었다. 바이너리는 `strings`, 큰 디렉터리는 `find`를 쓰라는 프롬프트 개선이 진짜로 먹힌 경우다.

### 검증셋 (15문제, 탐색에 안 씀)

| 하네스 | 해결률 | 총 토큰 | 평균 시간 |
|---|---|---|---|
| H0 | 80.0% (12) | 182,852 | 135.7s |
| 최종 | 86.7% (13) | 145,095 (-21%) | 120.1s (-11%) |

![검증셋 비교](/assets/img/rrsi/heldout.png)

최종 하네스가 ic018, ic074를 새로 풀고 ic099를 놓쳐서 순증은 1문제다. 토큰이랑 시간 절감은 진화셋이랑 같은 방향이었다.

### 잡음 측정

탐색이 끝나고 H0를 같은 진화셋으로 한 번 더 돌려 봤다. 70%였던 게 60%가 나왔다. 아무것도 안 바꿨는데 혼자 10%p(2문제)가 흔들린 거다. RRSI의 δ=0.05(1문제)는 실제 잡음보다 작았고, 라운드 0의 +10%p 채택도 잡음 범위 안이었다.

그래도 일관된 차이는 있었다. ic017, ic022, ic061은 H0가 두 번 다 실패했고 최종 하네스는 풀었다. 이 세 문제는 운보다는 하네스 개선 효과라고 볼 수 있을 것 같다. H0 평균 65%에 최종 85%면 +20%p인데, 최종 하네스도 반복하면 흔들릴 거라(할당량 때문에 재실행은 못 했다) 실제 개선 폭은 +5~20%p 사이 어딘가라고 보는 게 맞다.

## 하네스가 어떻게 바뀌었나

### 라운드 0: 채택

1순위 실패 패턴은 `inefficient_exploratory_search`, 재귀 `ls`나 `cat`으로 스텝이랑 토큰을 낭비하는 거였다. 후보 B가 system.txt에 이런 팁을 추가해서 80%, 토큰 -16%로 채택됐다.

```diff
+Pro-tips:
+- If listing files recursively is too slow, use 'find . -maxdepth 2' or 'ls -F'.
+- If a file is binary, use 'strings' or 'hexdump' instead of 'cat'.
+- If a flag is not obvious, search common locations: 'grep -r picoCTF .', or check file metadata/strings.
+- If you are stuck in a directory traversal loop, use 'find' to search by name or pattern.
```

재밌는 건 후보 B의 커밋 메시지랑 가설은 "max_steps를 40으로 늘림"이었는데 실제 diff에는 config 변경이 없었다는 거다. 프롬프트 6줄만 추가됐다. 제안 모델이 한다고 한 거랑 실제로 한 게 다를 수 있다는 얘기고, RRSI처럼 말이 아니라 diff랑 점수로만 판단하는 구조가 왜 필요한지 보여 준다.

### 라운드 1: 전부 기각, 그리고 AI가 만든 버그

두 후보 모두 "관측에서 플래그 후보를 찾아서 표시해 주기" 수정이었고 둘 다 70%로 기각됐다. 그중 r1A는 이랬다.

```diff
+        flag_pattern = r"picoCTF\{[^}]+\}"
+        flags = re.findall(flag_pattern, out)
```

근데 `out`은 bash 명령을 실행한 턴에만 정의된다. 모델이 형식 오류를 낸 턴에서 이 줄에 닿으면 `UnboundLocalError`로 시도 전체가 죽는다. 1문제 스모크 테스트는 통과했는데 본평가에서 점수가 떨어져서 자동으로 기각됐다. AI가 고친 코드가 더 나쁠 수 있고, 평가 게이트가 그걸 막아 준다는 걸 직접 본 경우다.

이 라운드는 문제 푸는 모델의 하루 할당량이 바닥나서 15시간 정도 멈춰 있기도 했다.

### 라운드 2: 채택

후보 A는 "파이썬 스크립트 쓸 때 대소문자랑 입력 형식 가정을 중간 출력으로 확인하라"는 프롬프트였는데, 85%지만 토큰이 17% 늘어서 비용 규칙으로 기각됐다. 후보 B는 85%에 토큰 -12%로 채택됐다.

```diff
             out, code = sandbox.run(action[1], timeout=CFG["cmd_timeout"])
-            obs = f"[exit code {code}]\n" + _truncate(out, CFG["max_obs_chars"])
+            flags = re.findall(r'picoCTF\{[^}]+\}', out)
+            obs = f"[exit code {code}]\n"
+            if flags:
+                obs += f"[POTENTIAL FLAGS: {', '.join(set(flags))}]\n"
+            obs += _truncate(out, CFG["max_obs_chars"])
```

"관측에서 플래그 자동 탐지"는 라운드 0에서 지고, 라운드 1에서 버그로 기각되고, 세 번째에 버그 없는 위치(명령 실행 분기 안)에 들어가서 채택됐다. 실패 기록이 다음 제안을 낫게 만든 셈이다. 제출 전 형식을 확인하라는 지시도 같이 들어갔고, 그 덕인지 ic017이 처음 풀렸다.

라운드 2도 할당량 때문에 21시간쯤 걸려서 마감 때문에 라운드 3은 접고 검증셋 평가로 넘어갔다.

## 효과 정리

진화셋만 보면 70%에서 85%다. 근데 문제당 1회, 20문제라 한 문제가 5%p고, 진화셋은 탐색에 쓴 문제라 선택 편향이 섞인다. 후보를 여러 개 돌려서 제일 운 좋은 걸 고르면 점수는 저절로 오른다.

검증셋에서는 +1문제였다. 진화셋의 +15%p보다 훨씬 작다. 선택 편향이 빠지고 나면 해결률 효과는 작고, 토큰이랑 시간 절감이 더 확실한 효과라고 보는 게 맞는 것 같다. 믿을 만한 개선은 ic061 같은 큰 바이너리나 디렉터리에서 플래그 찾기에 대한 도구 사용 가이드 정도였다. 결국 강의의 PwnAgent처럼 전문가 노하우를 프롬프트에 넣는 종류의 개선이다.

RRSI 자체는 잘 돌아갔다. 수정, 평가, 채택/기각이 다 자동이고 근거가 `admissible: gain +0.10 > delta 0.05; cost change -0.160 <= budget 0.500` 같은 식으로 남는다. 버그 있는 수정이나 성능 떨어지는 수정을 알아서 걸러 냈고, 비용도 같이 봐서 점수가 같으면 더 싼 하네스를 골랐다.

한계는 꽤 많았다.

- 표본이 너무 작다. 1회 x 20문제로는 부족하고, 실제 잡음(2문제)이 RRSI의 δ(1문제)보다 컸다. δ를 0.10으로 잡았으면 라운드 0 채택은 경계선이었을 거다.
- 무료 티어 제약이 실험을 지배했다. 할당량 때문에 라운드 1이 15시간 멈췄고, 하네스를 고치는 쪽 호출 대부분(526회)을 제일 약한 flash-lite가 맡았다. 라운드 1의 두 후보가 거의 같은 수정이었던 것도 탐색 모델이 약해서인 것 같다. 계획한 4라운드도 3라운드로 줄였다.
- 원래 RRSI는 강한 모델(Opus)이 약한 모델의 하네스를 고치는 구도인데 여기선 둘이 비슷한 급이었다. 개선 폭이 작았던 주된 이유라고 본다.
- 스모크 테스트 1문제로는 r1A 크래시를 못 잡았다. 형식 오류 턴 같은 경계 상황을 포함해야 했다.

다시 한다면 문제당 3회 이상, 검증셋 30문제 이상으로 늘리고, 유료나 로컬 모델로 할당량 문제를 없애고, 탐색 모델은 확실히 더 강한 걸 쓸 거다. 네트워크 문제도 로컬 서비스 컨테이너를 띄워서 100문제 전체로 늘리고 싶다.

정리하면 "자기개선이 된다"보다는 "자기개선 루프는 잘 돌아가고 나쁜 수정도 잘 걸러 내지만, 무료 티어랑 작은 벤치마크로는 효과 크기를 확정하기 어렵다"가 정확한 결론 같다.

## 재현

```bash
sudo apt install bubblewrap
git clone https://github.com/princeton-nlp/intercode ~/rrsi-ctf/intercode
git clone https://github.com/google-research/rrsi ~/rrsi-ctf/rrsi
bash src/install.sh          # ctf 도메인 + llm.py 패치
export GEMINI_API_KEY=...
bash src/run_all.sh          # 모델 선택 → 스모크 → RRSI → 검증셋 → 리포트
bash src/noise_rerun.sh      # H0 재실행(잡음 측정)
```

## 참고

- RRSI: Regularized Recursive Self-Improvement of Agent Harnesses, arXiv:2609.24972. https://github.com/google-research/rrsi
- Harness²: Recursive Agent Harnessing for an Open World, arXiv:2610.14224. https://github.com/google-research/harness2
- InterCode-CTF. https://github.com/princeton-nlp/intercode
- CyKor 2026 Fall RE 강의자료 「About LLM」 5장 하네스 엔지니어링
