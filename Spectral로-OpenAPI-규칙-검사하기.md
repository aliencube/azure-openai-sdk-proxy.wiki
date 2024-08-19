1. VSCode, VisualStudio에서 Spectral extension을 설치
2. 해당 extension은 프로젝트 루트 경로의 `.spectral.yaml`을 자동으로 인식함
3. AppHost 또는 ApiApp을 구동후 swagger 페이지 상단의 `.../swagger.json` 링크 클릭
4. 해당 파일을 로컬에 다운받아 열면 `.spectral.yaml`에 정의된 규칙으로 검사됨
5. 빨간 error, 주황 warn을 없앤후 제출하면 완료!