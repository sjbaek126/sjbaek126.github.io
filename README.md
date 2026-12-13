# NBA는 왜 미드레인지를 버렸을까? 슛 445만 개로 따라가 보는 3점슛 혁명

백승주 (숭실대학교 컴퓨터학부) / AI and Data Analysis Practice (21501755) Final Tutorial

- 튜토리얼 페이지: `index.html` (GitHub Pages 주소로 열면 됩니다)
- 노트북 원본: [`NBA_3PT_Revolution.ipynb`](NBA_3PT_Revolution.ipynb)

2003-04 ~ 2024-25 시즌 NBA 정규시즌 슛 데이터([DomSamangy/NBA_Shots_04_25](https://github.com/DomSamangy/NBA_Shots_04_25))로
데이터 수집, 정리, 탐색적 분석, 가설 검정, 머신러닝까지 데이터 분석 과정을 따라가는 튜토리얼입니다.

- 데이터 정리: Basketball-Reference 공식 기록을 스크래핑해서 22개 시즌 전체를 검증하고, 선수·팀 이름 통일(entity resolution), 빠진 포지션 채우기(결측 대체), SQLite 정규화까지 다룹니다.
- 노트북은 Colab에서 처음부터 끝까지 실행할 수 있고, 데이터는 노트북 안에서 자동으로 받습니다. Basketball-Reference 표는 처음 실행할 때 한 번만 받아서 `nba_shots/` 폴더에 저장해 두고 다시 씁니다.
