[react-dropzone라이브러리](https://react-dropzone.js.org/) 이용<br/>
[실습코드](https://github.com/up456/TrainingGround/commit/8a59d80e30b3b228415bd3352ce90486c03edd69)

# HTML
```html
<div className="plus-btn" {...getRootProps()}>
  <input {...getInputProps()} type="file" style={{ display: 'none' }} />
  +
 </div>
```
html구조는 file inpt을 활성화하는 버튼 안에 file input이 들어가 있는 형태. 

# React
```js
import {useDropzone} from 'react-dropzone'

  const onDrop = useCallback((acceptedFiles: File[]) => {
    if (acceptedFiles.length) {
      acceptedFiles.forEach((file: File) => {
        const reader = new FileReader();
        reader.readAsDataURL(file);

        reader.onloadend = (event) => {
          const imageUrl = event.target?.result as string;
          setImages((prev) => [...prev, imageUrl]);
        };
      });
    }
  }, []);

  const {getRootProps, getInputProps, isDragActive} = useDropzone({onDrop})
```
요소에 장착된 함수로 인해 onDrop함수에 `acceptedFiles`로 files 배열이 전달된다!
* `getRootProps`함수: file input을 활성활 시키는 버튼에 prop으로 장착
* `getInputProps`함수: file input에 prop으로 장착
* `isDragActive`함수: dragdrop이 불가능한지 알려주는 함수
