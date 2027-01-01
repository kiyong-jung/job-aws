# JOB AWS

채용 공고 한 건을 넣으면, 그 공고에 맞춘 프로젝트와 12주 공부 계획, 면접 질문을 만들어 주는 서비스입니다.

**[데모 써 보기](https://kiyong-jung.github.io/job-aws/)** · [1분 13초 영상](https://kiyong-jung.github.io/job-aws/video/)

[![홈 화면. 누르면 데모가 열립니다](docs/images/0-home.webp)](https://kiyong-jung.github.io/job-aws/)

AI Bootcamp Innovation Challenger 2026 최우수상 (한국산업기술진흥원장상)

## 화면으로 보기

AWS Forward Deployed Engineer 공고를 넣은 결과입니다. 데모에서 "AWS 공고로 해 보기"를 누르면 그대로 볼 수 있습니다.

### 1. 공고에서 역량을 뽑습니다

핵심 문장 37개에서 역량 58개를 찾았습니다. 역량마다 어느 문장에서 나왔는지 번호가 붙습니다.

![공고 문장과 역량 화면](docs/images/1-posting.webp)

### 2. 역량을 가장 많이 기를 수 있는 프로젝트를 고릅니다

논문과 GitHub 저장소 111,753개에서 하나를 고릅니다. 이 프로젝트로 못 기르는 역량은 다른 프로젝트의 방법을 빌려 채웁니다.

![프로젝트 선정 화면](docs/images/2-project.webp)

### 3. 프로젝트로 부족한 지식은 교육자료로 채웁니다

교육자료 14,385개에서 6개를 골랐습니다. 공고 문장과 자료 원문을 나란히 보여 줍니다.

![교육자료 화면](docs/images/3-materials.webp)

### 4. 한 주 공부 시간에 맞춰 12주로 나눕니다

주 14시간이면 작업 10개 중 8개가 들어가고 2개는 미룹니다. 시험 기간은 비워 둡니다.

![12주 계획 화면](docs/images/4-plan.webp)

### 5. 공고 문장마다 면접 질문을 붙입니다

공개 면접 질문 1,164개에서 먼저 찾고, 맞는 질문이 없으면 AI가 만듭니다. 답변 예시의 밑줄 친 숫자는 지어낸 값이라, 직접 해 본 결과로 바꿔 써야 합니다.

![면접 리포트 화면](docs/images/5-report.webp)

## 어떻게 만들었나

AI가 고르고, 코드가 근거를 확인합니다.

| 단계 | AI가 하는 일 | 코드가 하는 일 |
|---|---|---|
| 역량 | 공고 문장에서 역량을 뽑습니다 | 근거 문장이 공고에 없으면 그 역량을 버립니다 |
| 프로젝트 | 후보 100개가 역량을 다루는지 판정합니다 | 낱말 검색(BM25)으로 1,000개를 추립니다. 판정 근거로 든 구절이 원문에 없으면 등급을 내립니다 |
| 교육자료 | 후보 50개 중 역량을 가르치는 자료를 고릅니다 | 낱말 검색(BM25)으로 1,000개를 추립니다 |
| 12주 계획 | 쓰지 않습니다 | 선수 관계와 주당 시간을 지켜 배치합니다 |

1,000개에서 100개(교육자료는 50개)로 줄일 때는 Cohere Rerank 3.5를 씁니다.

## 실행하기

Python 3.12를 씁니다. 저장된 예시 결과를 보여 주므로 API 키가 없어도 됩니다.

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
PYTHONPATH=. .venv/bin/python -m demo --port 8770       # http://127.0.0.1:8770
PYTHONPATH=. .venv/bin/python -m pytest -q              # 테스트
```

<details>
<summary>새 공고로 단계별 실행하기</summary>

모델을 부르는 단계는 `cp .env.example .env` 로 파일을 만들고 키를 채운 뒤 돌립니다.

모든 명령은 레포 맨 위에서 `PYTHONPATH=.` 를 붙여 돌립니다. 예시 공고 이름은 `aws_fde`, `naver_ml_intern` 입니다.
예시 두 건의 m1·m2·m3 결과는 `m1_competency/data/results/`, `outputs/` 에 들어 있어, m4 와 데모는 모델을 부르지 않고 돌아갑니다.

```bash
.venv/bin/python -m m4_weekly.run aws_fde --hours 7              # m4: 12주 계획 (모델 안 씀)
.venv/bin/python -m m3_materials.pick aws_fde                     # m3: 교육자료 고르기 (모델을 씀)
.venv/bin/python -m m2_project aws_fde --local                    # m2: 프로젝트 고르기와 응용 (모델을 씀, 논문 DB 필요)
.venv/bin/python -m m1_competency.extract 공고.txt               # m1: 공고 글 파일에서 역량 뽑기 (모델을 씀)
```

- m1 의 추출·평가 실험(사람 정답과 견준 정밀도·재현율, 사람 둘의 일치도)은 `m1_competency/experiment/` 에 있습니다. 자세한 내용은 그 폴더의 README에 있습니다.
- 모델 호출은 `shared/llm.py` 한 곳에서 합니다. `.env` 에 `ANTHROPIC_API_KEY` 가 있으면 Anthropic API, 없으면 AWS Bedrock(`AWS_PROFILE`)으로 부릅니다. 같은 질문의 답은 `outputs/cache/` 에 저장해 다시 부르지 않습니다.
- m2 의 AI 판정은 예시 한 건에 3,500원 안팎이 들었습니다 (Bedrock 기준).

정적 사이트는 `PYTHONPATH=. .venv/bin/python -m demo.export_static site` 로 만듭니다. main에 올리면 GitHub Pages에 자동으로 배포됩니다.

</details>

<details>
<summary>데이터 출처</summary>

| 데이터 | 자리 | 만드는 법 · 출처 |
|---|---|---|
| 채용 공고 원문 | 예시 두 건만 | 회사의 저작물이라 모은 공고는 싣지 않습니다. `python -m m1_competency.collect fetch <회사>` 로 회사 채용 사이트에서 직접 모읍니다 (회사 목록은 `m1_competency/data/companies.json`) |
| 논문 목록 | `data/papers/` | git에 없습니다. `python -m m2_project.library papers` 로 다시 모읍니다 (2020~2026 탑티어 AI·시스템 학회 본회의 논문. 출처와 이용 조건은 `data/papers/README.md`) |
| GitHub 저장소 목록 | `data/github_repos/` | git에 없습니다. `python -m m2_project.repos collect` 로 다시 모읍니다 (별 200개 이상, `GITHUB_TOKEN` 있으면 빠르다) |
| 면접 질문·교육자료·프로젝트 표 | `data/banks/` | 칸 설명은 `data/banks/_schema.csv` |
| 교육자료 은행 | `m3_materials/data/edu_bank.csv` | 공개 강의 저장소에서 제목·주소·첫 문단 요약만 모았습니다. 저장소와 라이선스는 `edu_bank_NOTICE.md` |
| 12주 계획 생성기 | `m4_weekly/generator/` | 팀원 가온의 [gaori2952/Round_labcurriculum](https://github.com/gaori2952/Round_labcurriculum) 을 옮겨 넣었습니다 |

수집기는 robots.txt 를 따르고 한 호스트에 초당 한 번만 요청합니다 (`shared/web.py`).

</details>

<details>
<summary>폴더 구조</summary>

```
shared/          설정(.env 읽기), 모델 부르기와 비용 장부, 표 읽기·쓰기, 웹에서 받기
m1_competency/   공고에서 역량 뽑기. experiment/ 는 추출·평가 실험, data/results/ 는 예시 두 건의 결과
m2_project/      프로젝트 DB 만들기(library, repos), 찾기(local), 판정(pick), 응용(adapt)
m3_materials/    교육자료 은행 만들기(bank, collect_more), 고르기(pick)
m4_weekly/       12주 계획 (생성기 실행)
demo/            화면 서버(server.py, pipeline.py), 화면(static/), 저장된 예시 결과(data/), 저장본 만들기(design/)
tests/           모듈별 테스트 (모델과 네트워크를 쓰지 않음)
outputs/         실행 결과. 예시 두 건의 결과만 있음
```

</details>

## 팀

네 명이 단계를 나눠 만들었습니다.

- **정기용** (팀장): 프로젝트 고르기, 다섯 단계를 잇는 데모 화면
- **팀원 세 명**: 역량 뽑기, 교육자료와 면접 질문, 12주 계획([gaori2952/Round_labcurriculum](https://github.com/gaori2952/Round_labcurriculum))

## 라이선스

코드는 [Apache License 2.0](LICENSE) 으로 공개합니다. 데이터 파일은 각 출처의 이용 조건을 따릅니다 (위 "데이터 출처" 참고).
데모 화면의 글꼴 Pretendard 는 SIL Open Font License 1.1입니다 (`demo/static/fonts/OFL-Pretendard.txt`).
