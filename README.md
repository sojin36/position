# 📍 CSS Position Practice

CSS의 position 속성을 배우고 요소 배치를 직접 해 보는 실습 프로젝트입니다.  
기본 박스 스타일부터 relative, absolute, fixed, sticky까지 여러 위치 지정 방식을 비교하고, 배경 이미지 고정 효과도 연습했습니다.

## 📌 Tech Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

## 📚 Study Contents

### 1. Box & Color

* `<style>` 태그에 내부 스타일시트 작성
* `width`, `height`로 박스 크기 지정
* `background-color`에 색상 이름(`mediumaquamarine`)을 넣어 배경색 표현
* 클래스 선택자(`.box`)로 요소에 스타일 적용

### 2. Position

* `static` : 기본 배치 방식
* `relative` : 원래 자리를 기준으로 이동
* `absolute` : 가장 가까운 위치 지정 부모를 기준으로 배치
* `fixed` : 화면(뷰포트)을 기준으로 고정
* `top`, `right`, `bottom`, `left`로 위치 조정
* `z-index`로 요소가 겹치는 순서 조절

### 3. Sticky

* `position: sticky`로 스크롤할 때 요소를 특정 위치에 고정
* 스크롤하는 동안 메뉴나 제목이 화면에 붙어 있는 효과 구현

### 4. Background Attachment

* `background-attachment`로 배경 이미지 고정 효과 적용
* `scroll`과 `fixed`를 비교하며 스크롤할 때 배경이 어떻게 움직이는지 확인

## 📁 Project Structure

```
position/
├── images/
├── attack.css
├── attackment.html
├── index.html
├── position2.css
├── position2.html
├── stiky.css
├── stiky.html
├── images.zip
├── images (1).zip
└── README.md
```

## 🎯 Goal

CSS position 속성마다 기준점과 동작이 어떻게 다른지 이해하고, 원하는 위치에 요소를 자유롭게 배치하는 것을 목표로 합니다.  
고정 메뉴, 겹치는 레이아웃, 스크롤 효과처럼 실제 웹사이트에서 자주 쓰이는 배치 방식을 직접 만들어 보면서 익히고자 합니다.

## 📝 Notes

학원 수업에서 배운 CSS position 개념을 바탕으로 주제별 HTML·CSS 파일을 만들어 실습했습니다.  
같은 요소에 여러 position 값을 적용하고 결과를 비교하면서, 요소가 어떤 기준으로 배치되는지 익히는 데 집중했습니다.
