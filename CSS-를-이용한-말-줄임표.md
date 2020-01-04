## multi-line 에서의 말줄임표

한줄일 경우 `text-overflow:ellipsis` 를 사용하면 말 줄임표를 사용 할 수 있다.

- [참조](https://developer.mozilla.org/en-US/docs/Web/CSS/text-overflow)

하지만 멀티라인일 경우에는 `line-clamp`를 사용해야한다.

```css
display: -webkit-box;
-webkit-line-clamp: 3; /* 라인 수 */
-webkit-box-orient: vertical; /* box의 방향 설정 */
```

## 미지원 브라우저

미지원 브라우저의 경우 `display:block`으로 설정해주고 `height`를 지정해주면 된다.
`height`는 `line-height`와 라인 수 를 곱하면 된다.
