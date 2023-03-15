# HTML

- 개념

HTML은 Hypertext Markup Language의 줄임말로 하이퍼텍스트를 작성하기 위해서 개발되었습니다.

웹문서를 만들기 위한 기본적인 웹 언어입니다.

## HTML 태그

- 개념

웹 문서상의 대상이 되는 부분에 대한 표시

(글씨 크기, 글자색, 글자 모양 , Link 등)

- 사용법

`<태그> 태그 대상 </태그>`

내가 표시하고 싶은 대상의 양쪽에 사용할 태그 이름을 '<', '>' 사이에 적어 주면 됩니다.

그리고 사용한 태그의 끝에는 끝맺음의 의미로 '/'을 태그 앞에 적어 주면 됩니다.

### `<table>` 태그

: HTML 문서에서 표를 만드는 태그. 행과 열을 표현하기 위해 `<tr>`, `<td>`등의 태그와 함께 작성하게 됩니다.

- `<tr>` 태그는 표의 행을 나타냅니다.

- `<td>` 태그는 표의 열을 나타내며, `<tr>` 태그 하위에 위치합니다.


```
예제

<table>
	<tr>
		<td>섹션1</td>
		<td>섹션2</td>
	</tr>
	<tr>
		<td>섹션3</td>
		<td>섹션4</td>
	</tr>
	<tr>
		<td>섹션4</td>
		<td>섹션5</td>
	</tr>
</table>
```

```
출력결과

섹션1 | 섹션2
ㅡㅡㅡ| ㅡㅡㅡ
섹션3 | 섹션4
ㅡㅡㅡ| ㅡㅡㅡ
섹션4 | 섹션5
 
```

### `<div>` 태그

- 개념

웹사이트의 레이아웃(전체적인 틀)을 만들때 주로 사용합니다.웹페이지에서 논리적 구분을 정의합니다.

div 태그를 사용하여 각각의 블록(공간)을 알맞게 배치하고 CSS를 활용하여 스타일을 적용할 수 있습니다.

- 속성

`style` : 스타일  
`width` : 가로 크기 
`height` : 세로 크기 
`border` : 테두리 굵기 
`background-color` : 배경 색상 
`float` : 정렬
`margin` : 여백

1. `style`은 `<div>`태그의 스타일을 지정해주는 것으로 다른 속성들을 사용할 수 있게끔 해줍니다. `<div style="">`

2. `width`는 `<div>`의 가로 크기를 정해줍니다. px(픽셀)단위로도 정할 수 있고 %(비율)단위로도 정할 수 있습니다.

3. `height`는 `<div>`의 세로 크기를 정해줍니다. px(픽셀)단위로도 정할 수 있고 %(비율)단위로도 정할 수 있습니다.

4. `border`은 `<div>`의 테두리의 굵기를 정해줍니다. 숫자가 클수록 굵기가 굵어집니다.

5. `background-color`은 `<div>`태그의 배경색상을 정하는 속성입니다.

6. `float`은 `div`의 정렬(좌,우)을 하는 속성입니다. 가운데정렬은 안됩니다.

7. `margin`은 `div`의 정렬기준 끝에서부터 여백을 주는 속성입니다. `(margin-top,margin,-bottom,margin-left,margin-right)`


```
예제

<%@ page language="java" contentType="text/html; charset=EUC-KR"
    pageEncoding="EUC-KR"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=EUC-KR">
<title>Insert title here</title>
</head>
<body>
<div style="background-color:red">첫번째 영역</div>
<div style="width:100px; height:100px; background-color:#CF0">두번째 영역</div>
<div style="width:50px; height:50px; border:1px solid black; background-color:yellow">세번째 영역</div>
<div style="width:100px; height:50px; border:3px solid black; float:right">네번째 영역</div>
<div style="width:30; height:30px background-color:green; float:left; margin:30px;">네번째 영역</div>
</body>
</html>
```

결과

![image](https://user-images.githubusercontent.com/112923172/225210946-6a6d7d4a-1587-4aa5-bf01-5e04d91b6626.png)


### `<form>` 태그

- 개념

웹 페이지에서의 입력 양식을 의미합니다. 로그인 창이나, 회원가입 폼 등이 이에 해당됩니다.

텍스트 필드에 글자를 입력하거나, 체크박스나 라디오 버튼을 클릭하고 제출 버튼을 누르면 백엔드 서버에 양식이 전달되어 정보를 처리하게 됩니다.

- 속성

`name`: 폼의 이름

`action`: 폼 데이터가 전송되는 백엔드 url

`method`: 폼 전송 방식 (GET / POST)

...




