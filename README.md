## 마크다운 사용법
1. \#~##### 문단 제목
2. - 또는 * 문단 표시
3. ** 또는 __ 감싸서 볼드체
4. * 또는 _ 감싸서 기울게
5. ' 감싸서 한줄 코드
6. '''  감싸서 여러줄 코드
7. \> 인용문
8. \>> 인용문 안에 인용
9. --- 가로줄
10. [이름](주소) 링크
11. [이름](주소) 그림


### 메뉴얼

#### 1. _config.yml : 사이트 전체 설정 파일

#### 2. index.md : 첫 화면 (홈페이지) 설정

#### 3. 블로그 편집
MD파일 front matter로 인식 >> title, parent, nav_order만 적어주면 됨 (nav 생략 시 제목 순)

> title: 메뉴 및 페이지 제목

> parent: 상위 페이지의 title과 정확히 일치시키면 그 아래로 중첩됩니다. (v0.10+부터는 옛날 문서에 나오던 has_children이나 grand_parent 없이 parent만 이어 붙이면 3단계 이상 무제한 중첩됩니다.)

> nav_order: 같은 레벨 내 정렬 순서 (숫자가 작을수록 위, 생략 시 제목순)

> has_toc: false: 부모 페이지 하단에 자동으로 생기는 "하위 페이지 목록(Table of Contents)"을 숨기고 싶을 때 사용

> nav_exclude: true / search_exclude: true: 특정 페이지를 사이드바나 검색에서 제외

> last_modified_date: 2026-12-30: _config.yml의 last_edit_timestamp: true와 함께 사용 시 하단에 마지막 수정일 표시

>Collections(컬렉션)로 대주제 구역 나누기 공부 주제가 많아지면 _algorithm/, _cs/처럼 밑줄(_)로 시작하는 폴더를 만들고 _config.yml의 collections + just_the_docs.collections에 등록하면 사이드바가 카테고리 구역별로 깔끔하게 분리되며, nav_fold: true로 접고 펼칠 수도 있습니다.

