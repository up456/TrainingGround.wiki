# html
```HTML
<label class="switch">
    <input id="switch" type="checkbox">
    <span class="slider"></span>
</label>
```
1. 라벨 안에 on/off기능을하는 체크박스 input을 넣고 숨김처리를 한다.
2. 실질적으로 보여지는 스위치 요소르 넣고 디자인을 넣어준다.
3. 스위치 요소에 가상요소를 넣고, input이 checked일때 스위치와 가상요소에 변화를 주면 구현완료!


# css
```CSS
.switch {
  position: absolute;
  width: 60px;
  height: 34px;
}

.switch input {
  display: none;
}

.slider {
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  position: absolute;
  cursor: pointer;
  background-color: gray;
  border-radius: 34px;
  transition: 0.4s;
}

/* ! */
.slider::before {
  position: absolute;
  content: "";
  height: 26px;
  width: 26px;
  left: 4px;
  bottom: 4px;
  background-color: white;
  transition: 0.5s;
  border-radius: 50%;
}

input:checked + .slider {
  background-color: black;
}

input:checked + .slider::before {
  /* ! */
  transform: translateX(26px);
}
```