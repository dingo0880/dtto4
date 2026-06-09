디토 시니어 친화형 키오스크 전체 패키지 - 인덱스 비율 수정본

구성:
- index.html : 첫 선택 화면
- hospital.html : 디토 병원 키오스크
- cafe.html : 디토 카페 키오스크
- README.txt

수정 내용:
- index.html에도 병원/카페와 같은 tablet-scale-stage, tablet-scale-frame CSS를 추가했습니다.
- 휴대폰에서 인덱스 화면만 한쪽으로 밀리던 문제를 수정했습니다.
- cafe.html과 hospital.html은 정상 작동하던 최종본 그대로입니다.

업로드:
ZIP을 압축 해제한 뒤 index.html, cafe.html, hospital.html, README.txt를 GitHub 저장소 루트에 각각 업로드하세요.


추가 수정:
- cafe.html에서 빵 카테고리 메뉴는 옵션창 없이 바로 장바구니에 담기도록 수정했습니다.
- 음료 메뉴는 기존처럼 옵션 선택창이 열립니다.


추가 수정:
- 카페 키오스크 옵션을 카테고리별로 분리했습니다.
  - 커피: 온도, 진하기, 시럽, 휘핑, 사이즈
  - 주스: 차갑게, 당도, 얼음량, 사이즈
  - 스무디: 차갑게, 당도, 토핑, 사이즈
  - 빵: 옵션창 없이 바로 장바구니 담기
