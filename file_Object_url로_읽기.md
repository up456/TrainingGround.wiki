 `<input type="file"/>`로 받은 file오브젝트를 FileReader를 사용하면 url로 읽을 수 있다.
```js
const onChangeFile = (event: React.ChangeEvent<HTMLInputElement>) => {
    const file = event.currentTarget.files?.[0];  // 1. file객체 가져옴
    if (file) {
      const reader = new FileReader();  // 2. 파일리더기 생성
      reader.readAsDataURL(file);       // 3. 파일리더기로 file을 Url로 읽기

      reader.onloadend = (event) => {   // 4. 파일리더기의 결과값이 3번때문에 url로 전달됨
        const imageUrl = event.target?.result as string; // 5. result의 타입이 다양함으로 string으로 확정
        setImages((prev) => [...prev, imageUrl]);
      };
    }
  };
```