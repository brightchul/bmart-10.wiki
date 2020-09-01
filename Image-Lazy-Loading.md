# 이미지 레이지 로딩

이미지를 많이 사용하는 페이지를 사용자가 접속하는 상황을 가정해봅시다.

처음 페이지로딩시에 페이지에 사용되는 이미지를 모두 다운받는다면 다음 두가지 문제점이 존재합니다.

- 이미지를 다운받는 데이터가 소모함
- 이미지를 다운받는만큼 시간을 소모함

서버의 부하도 늘어나고, 네트워크 환경이 불안정한 경우에는 로딩에 시간이 걸려 사용자가 이탈할 수도 있습니다.

이러한 문제를 해결하기 위해서 웹에서는 사용자에게 보이는 페이지의 이미지만을 로딩하여 보여주는 Lazy Loading을 사용하고 있습니다.

Lazy Loading은 지연 로딩을 통하여 사용자에게 모든 이미지를 보여주는 것이 아닌 스크롤 및 원하는 노출 시점에 도달할 때 로드 하는 방식입니다.

## 스크롤 이벤트를 감지해 구현

다음과 같은 구조의 html을 생성합니다.

```html
<div class="image-container">
  <img class="image" data-lazy="./img/1.jpg" alt="img" />
  <img class="image" data-lazy="./img/2.jpg" alt="img" />
  <img class="image" data-lazy="./img/3.jpg" alt="img" />
  <img class="image" data-lazy="./img/4.jpg" alt="img" />
  <img class="image" data-lazy="./img/5.jpg" alt="img" />
</div>
```

```javascript
// 모든 이미지 파일 선택
const images = document.querySelectorAll("img");

window.addEventListener("scroll", (event) => {
  images.forEach((img) => {
    const rect = img.getBoundingClientRect().top;

    if (rect <= window.innerHeight) {
      // 이미지가 보일 타이밍을 계산
      const src = img.getAttribute("data-lazy"); // img 태그의 data-lazy에 저장해둔 이미지 경로를 붙여준다.
      img.setAttribute("src", src);
    }
  });
});
```

위 방식은 윈도우의 scroll 이벤트를 감지하고 각 이미지들의 좌표를 계산하는 방법입니다.

좌표를 통해 현재 이미지가 보여야할 경우 이미지 태그들에 src를 치환해 이미지의 로딩이 일어납니다.

따라서 scroll 할 때마다 각 이미지에 대한 상단으로 부터의 위치를 지정하고, 그 위치가 페이지의 높이 내에 들어왔다면 이미지의 로딩이 일어납니다.

하지만 이 경우는 scroll 에 event listener를 할당하는 굉장히 리소스 낭비가 심한 방법입니다.

심지어 모든 이미지가 로딩이 끝나도 계속해서 이미지의 위치를 계산하게 됩니다.

## Intersection Observer API

[Intersection Observer API](https://developer.mozilla.org/ko/docs/Web/API/Intersection_Observer_API)

> Intersection Observer API는 타겟 요소와 상위 요소 또는 최상위 document 의 viewport 사이의 intersection 내의 변화를 비동기적으로 관찰하는 방법입니다.

어떤 엘리멘트가 화면에 노출되었는지를 알려주는 API 입니다.

공식문서에서 이 API를 사용할 예시를 다음과 같이 들었습니다.

- 페이지가 스크롤 되는 도중에 발생하는 이미지나 다른 컨텐츠의 지연 로딩.
- 스크롤 시에, 더 많은 컨텐츠가 로드 및 렌더링되어 사용자가 페이지를 이동하지 않아도 되게 하는 infinite-scroll 을 구현.
- 광고 수익을 계산하기 위한 용도로 광고의 가시성 보고.
- 사용자에게 결과가 표시되는 여부에 따라 작업이나 애니메이션을 수행할 지 여부를 결정.

대부분 tag가 현재 화면에 보이는지 아닌지의 여부인데요,

이 예시를 이용해 위 코드를 좀더 단순하게 만들어봅시다.

```javascript
const options = { threshold: 1.0 };
const callback = (entries, observer) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      observer.unobserve(entry.target);
      console.log("화면에서 노출됨");
    } else {
      console.log("화면에서 제외됨");
    }
  });
};

const observer = new IntersectionObserver(callback, options);

observer.observe(document.getElementById("id"));
```

해당 과정들은 다음과 같습니다.

1. Intersection Observer 객체를 생성하면서, Callback Function 과 option 을 전달한다.
2. Intersection Observer 에서 observe 로 구독할 Target Element 를 추가한다.
3. Target Element 가 options.threshold 로 정의한 Percent(%) 만큼 화면에 노출 혹은 제외 되면, entries 배열 에 추가하고, Callback Function 을 호출한다.
4. Callback Function 에서 전달 받은 entries 배열을 확인하면서, isIntersecting 으로 노출 여부를 확인한다.
5. 만약 더이상 Target Element 를 구독할 필요가 없다면, IntersectionObserver 에서 unobserve 로 제거 할 수 있다.

## React Lazy Loading Component

이제 위 Intersection Observer API를 이용해 React로 Lazy Loading을 구현해보겠습니다.

아래 예제 방식에는 CustomEvent를 이용한 방법이 사용되었는데요, 꼭 사용하지 않아도 괜찮습니다.

state로 로딩의 여부를 관리하는 점에 유의해주세요

[MDN - CustomEvent](https://developer.mozilla.org/ko/docs/Web/API/CustomEvent/CustomEvent)

해당 컴포넌트의 로직은 다음과 같습니다.

1. CustomEvent를 이용해 "loadImage" 이벤트가 발생하면 isLoad state를 true로 변경하고 이벤트를 해제하도록 구성한다.
2. Intersection Observer API를 이용해 화면에 보이면 CustomEvent를 발생한다.

매우 간단하죠??

Intersection Observer API는 DOM에 설정해야 하므로 React에서 DOM을 이용하기 위해 ref를 사용했음에 유의합시다.

[React - Ref와 DOM](https://ko.reactjs.org/docs/refs-and-the-dom.html)

```typescript
import React, { useRef, useState, useEffect } from "react";
import styled from "styled-components";
import PLACE_HOLDER from "./placeholder.jpg";

type Props = {
  imageURL: string;
};

let observer: IntersectionObserver | null = null;

function onIntersection(
  entries: IntersectionObserverEntry[],
  io: IntersectionObserver
): void {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      io.unobserve(entry.target);
      entry.target.dispatchEvent(new CustomEvent("loadImage"));
    }
  });
}

const Image = styled.div<Props>`
  background-image: url("${(props): string => props.imageURL}");
  background-repeat: no-repeat;
  background-size: cover;
`;

export default function LazyImage(props: Props): JSX.Element {
  const imgRef = useRef<HTMLImageElement>(null);
  const [isLoad, setIsLoad] = useState(false);

  useEffect(() => {
    function loadImage(): void {
      setIsLoad(true);
    }

    const imgEl = imgRef.current;
    imgEl && imgEl.addEventListener("loadImage", loadImage);
    return (): void => {
      imgEl && imgEl.removeEventListener("loadImage", loadImage);
    };
  }, []);

  useEffect(() => {
    if (!observer) {
      observer = new IntersectionObserver(onIntersection, {
        threshold: 0.5, // 절반이 보일 때 로딩함
      });
    }
    imgRef.current && observer.observe(imgRef.current);
  }, []);

  return (
    <Image
      ref={imgRef}
      imageURL={isLoad ? `${props.imageURL}` : PLACE_HOLDER}
    />
  );
}
```
