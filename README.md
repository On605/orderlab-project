# Orderlab Project

Name: SJW
Student ID: 32222345

## 실행 방법
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    python -m pip install -r requirements-dev.txt
    ruff check .
    ruff format --check .
    python -m pytest -v --cov=orderlab
    python generate_report.py

## 워크플로 (.github/workflows)
- ci.yaml: push/PR 시 lint + test (ubuntu, windows), coverage.xml artifact 업로드
- ci-cd.yaml: quality 통과 후 main push일 때만 GitHub Pages 배포
- push-issue.yaml: push 시 gh api로 Issue 자동 생성

## 배포 주소
https://on605.github.io/orderlab-project/

## 실패 재현 기록
- Level 1: 기댓값을 20_001로 바꿔 pytest 실패 확인 후 복구
- Level 2: 배송비 조건을 < 에서 <= 로 바꿔 경계값 테스트가 버그 검출
- cf651b6: ruff format 실패(줄 끝 공백)로 deploy 미실행 → ruff format . 후 dd09842에서 통과 및 배포
