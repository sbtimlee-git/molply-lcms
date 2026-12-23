# MolPly-LCMS — Agilent `.D` LC-MS Web Analysis Workbench

- **Live Web App (Production)**: https://sbtimlee-git.github.io/molply-lcms/
- **Dev Preview**: https://sbtimlee-git.github.io/molply-lcms/dev/
- **버그 제보 / 피드백 (Issues)**: https://github.com/sbtimlee-git/molply-lcms/issues

웹 브라우저에서 바로 **Agilent ChemStation `.D`** LC-MS 데이터를 시각화·분석할 수 있는 **MolPly-LCMS**의 공식 배포 저장소입니다. (KR / EN 지원)

## 주요 기능

- **Agilent `.D` 브라우저 직접 파싱**: `.zip` 압축 파일 및 `.D` 폴더(드래그 앤 드롭 포함)를 설치 없이 바로 열어 `UV · TIC · BPC · EIC` 크로마토그램, 질량 스펙트럼(MS), LC 메서드·구배 조건을 분석합니다.
- **스펙트럼 분석 & 피크 적분 · 순도**: 자동/수동 피크 적분, 분석 구간 지정, UV↔MS 튜브 지연 보정, 배경 차감, 주요 피크(Major Peak) UV 순도 및 MS 스펙트럼 균일성 검사, 투명 배경 이미지 복사·PNG/CSV/HTML 리포트 내보내기를 지원합니다.
- **타겟 화합물 · Adduct · 동위원소 패턴 검증**: 분자식·SMILES·분자량 입력으로 ESI+/ESI- Adduct 검출, EIC 오버레이, 이론·실측 동위원소 분포 코사인 매칭률을 계산합니다.
- **반응 구조 그리기 · 자동 매칭**: 내장 [MolPly](https://sbtimlee-git.github.io/molply/) 에디터로 반응식을 그리면 반응물·공동 반응물·중간체·생성물·촉매·리간드·산/염기·시약·용매의 질량과 피크를 스텝 순서대로 자동 매칭합니다.
- **다중 스펙트럼 분석 & 반응 모니터링**: Overlay / Stacked 비교, 정규화(정규화 안 함 · 최대 피크 기준 · 총 면적 기준), Y축/사선 간격 조절, 드래그 크기·글씨 크기 조절, 구간별 전환율 모니터링을 지원합니다.

## 보안 및 로컬 처리 (Local-Only Privacy)

- 업로드한 모든 LC-MS `.D` / `.zip` 데이터 파싱, 크로마토그램·질량 스펙트럼 연산, 피크 적분, 동위원소 패턴 계산은 **100% 사용자 브라우저 내부에서만 수행**되며 분석 데이터가 외부 서버로 전송되지 않습니다.

## 라이선스 및 오픈소스 고지

- **License**: [MIT License](./LICENSE)
- **Open-Source Notices**: [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)
