# 들여쓰기

HTML / CSS / JS 모두 들여쓰기는 4**칸(프리티어)**입니다.

# HTML

## 클래스명

```jsx
[기능-용도] 

ex)
서치용 헤더 > .header-search
sns 리스트 > .list-sns
랭귀지선택 버튼 > .btn-lang
```

- [[W3C validator](https://validator.w3.org/)](https://validator.w3.org/)를 통과할 수 있도록 웹 표준에 맞게 작성
- 시맨틱 태그 사용 및 접근성을 고려하도록 노력하기

# CSS

## CSS 속성 순서

```jsx
1. display
  1.1 justify-content
  1.2 align-items
  1.3 기타 flex, grid 관련 속성들...
2. overflow
3. float
4. position
  4.1 top / bottom / left / right
  4.2 z-index
  4.3 transform
5. width / height
6. padding / margin
7. border
8. background
9. color / font
10. animation
11. 기타
```

## 따옴표

- **작은 따옴표** 사용

```css
.container {
  color: 'red';
}
```

- url() 안에 경로는 따옴표 사용하지 않음

```css
@import url(https://www.google.com/css/maia.css);
```

- `@charset "UTF-8"`과 같은 경우에만 큰따옴표 사용

```css
@charset "UTF-8"
```

# JS

- ES6+ 문법 사용
- var 금지
- 세미콜론 필수
- **작은 따옴표** 사용

## 변수명

- 일반적인 변수, 함수: **camelCase**

```jsx
let myVar = 1;

const myArr = [1, 2, 3];

function myFunction() {