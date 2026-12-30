| 약속된 폴더 경로 | 역할 |
| --- | --- |
| `_sass/` | SCSS 스타일 파일을 두는 곳 (Just the Docs는 특히 `_sass/custom/custom.scss`를 자동 로드) |
| `_includes/` | 헤더·푸터·`<head>` 등 HTML 조각을 덮어쓰는 곳 |
| `_layouts/` | 페이지 전체 뼈대(레이아웃)를 두는 곳 |
| `_data/` | 사이트 목록 같은 YAML/JSON 데이터를 두는 곳 (`site.data.파일명`으로 불러옴) |


index.md의 layout: home이 Just the Docs의 메인 CSS를 모든 페이지에 자동 로드합니다.

  
Just the Docs 테마 내부의 메인 SCSS 파일 맨 마지막에는 사용자의 _sass/custom/custom.scss를 자동으로 합쳐서 컴파일하는 코드가 이미 들어 있습니다.

  
그래서 custom.scss에 .site-grid, .site-card 스타일을 정의해 두기만 하면, index.md에서 class="site-grid"를 썼을 때 자동으로 바둑판 디자인이 적용됩니다.
