# Flex & Grid 페이지에 기여하는 방법
- `src/pages/flex/article.md` 또는 `src/pages/grid/article.md` 파일을 수정하면 홈페이지에 바로 반영이 됩니다.
- 마크다운 문법으로 작성하시되, 일부 문법(에디터 삽입, 이미지 삽입 등)이 약간 다를 수 있습니다.
- 깃헙에서 md파일에 **직접 수정하지 마세요!** 이 repo를 clone해서 브랜치를 만들고 그 브랜치에서 md파일을 수정하고 커밋 후 PR을 날려주세요.
- PR 전에는 로컬에서 잘 작동하는지 확인 부탁드립니다🙏 (마크다운 파서가 완전하지 않아서 버그가 생길 수 있습니다..)

# 문법
- `#`, `##`, `###` 제목 및 소제목
- `-` 리스트(ul)
- `1.`, `2.` 리스트(ol)
- `![이미지제목](이미지링크)` 이미지
  - 이미지 제목은 이미지 하단에 `figcaption`태그로 삽입됩니다. (없어도 됩니다)
  - 이미지 링크는 반드시 `images/이미지파일명`으로 작성해주세요.
  - 이미지는 md파일과 같은 폴더에 있는 images 폴더에 업로드하면 됩니다.
  - 만약 이미지의 너비를 설정하고 싶다면 이미지 파일 이름에 `__가로픽셀`을 추가하고 링크도 동일하게 변경하면 됩니다. (ex `images/001__360.png` => 360픽셀로 렌더링됨)
- `[링크제목](링크주소)` 링크
- `| 표 제목 | 표 제목 | 표 제목 |`
- `| ------ | ------ | ------ |`
- `| 표 내용 | 표 내용 | 표 내용 |` 표
  - 표 내용을 정렬하는 `:----`, `----:`, `:----:`와 같은 문법은 지원하지 않습니다.
- `**강조할 내용**` 강조(굵게 표시, `<strong>`)
- `` `키워드` `` 키워드(배경색, 글자색 변경, `<code>`)
- `` ```코드``` `` 코드 블럭
  - 첫 번째 `` ``` `` 뒤에 `editor`를 입력하고 내부에 에디터 태그를 입력하면 에디터를 추가할 수 있습니다.
  - editor 태그 작성 방법은 기존의 md파일 또는 [여기](https://github.com/tesseractjh/fg-editor)를 참고하세요.
- `<br />` 줄바꿈

- 이 이외에는 모두 p 태그로 처리됩니다.
- 리스트는 두 칸 공백으로 depth를 인식합니다.
- 현재 마크다운 파서가 이스케이프 문자를 인식하지 못하므로 가급적 맨 앞에서 `#`, `*` 등의 문자를 사용하지 않는 것을 권장합니다.

# 예시
![image](https://user-images.githubusercontent.com/67459853/172853977-463c9bad-104b-42bf-a40e-1fe5575bd096.png)
```
## 1.4. Flex의 특징

Flex는 부모와 자식 태그가 필요하고, 부모 요소(`flex-container`)와 자식 요소(`flex-item`)에 적용하는 속성이 구분되어 있다. 이 때, 속성의 영향은 **컨테이너의 직계자식까지만 영향**을 준다는 특징이 있으니 주의해야 한다. `flex-container`에는 정렬 방식과 item의 배치 흐름을 정의하고, `flex-item`에는 크기, 속성, 순서를 정의한다.

<br />

- `flex-container`의 속성 : **flex-direction, flex-wrap, justify-content, align-items, align-content** 등
- `flex-item`의 속성 : **flex, flex-grow, flex-shrink, flex-basis, align-self, order, z-index** 등

|                 | 기본 속성 | 적용 대상                  |
| --------------- | --------- | -------------------------- |
| flex-direction  | row       | flex containers            |
| justify-content | normal    | flex containers            |
| align-items     | normal    | all elements               |
| align-content   | normal    | multi-line flex containers |
| flex-wrap       | nowrap    | flex containers            |
| flex-basis      | auto      | flex items                 |
| flex-grow       | 0         | flex items                 |
| flex-shrink     | 1         | flex items                 |
```

![image](https://user-images.githubusercontent.com/67459853/172854507-77c5601e-bd62-4643-9a8b-792acb2715ae.png)
~~~
```css
.container {
  display: grid;
  grid-template-columns: [col-1] 1fr [col-2] 1fr [col-3] 1fr [col-4];
  /* grid-template-columns: 1fr 1fr 1fr 과 같다. */
  grid-template-rows: [row-1] 1fr [row-2] 1fr [row-3] 1fr [row-4];
  /* grid-template-rows: 1fr 1fr 1fr 과 같다. */
}
```

각각의 라인에 이름을 정해주고 이 이름을 각 아이템 요소의 `grid-column-start` , `grid-column-end` , `grid-row-start` , `grid-row-end` 속성에 지정해주면 된다.

![](024.png)
~~~

![image](https://user-images.githubusercontent.com/67459853/172855673-53059414-da89-4269-b1a0-622e66ced27c.png)
~~~
## 5.1. flex-wrap: nowrap

flex-wrap 속성 중 nowrap의 속성에 대해서 알아보자. flex-wrap는 작성자가 따로 설정하지 않는다면 기본값인 nowrap으로 설정된다. flex-wrap: nowrap을 사용하였을 때, 아래 그림과 같이 자식 요소(아이템)의 크기가 부모 요소(컨테이너)의 크기에 맞춰 일정 비율만큼 줄어드는 것을 확인할 수 있을 것이다.

```editor
<div data-mode="snippet" class="fg-editor css-flex">
  <code data-hidden="true">
    .container {
      padding: 10px;
      border: 3px solid var(--gray-8);
      border-radius: 16px;
    }
  </code>
  <code data-snippet="nowrap(기본값)" data-item="8">
    .container {
      display: flex;
      flex-wrap: nowrap;
    }
  </code>
</div>
```
~~~