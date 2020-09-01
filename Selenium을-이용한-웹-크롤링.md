# 웹 크롤링 하기



## 웹 크롤링은 무엇이며 무엇으로 하는가?

웹 페이지를 가져와서 데이터를 추출하는 것이 크롤링이다. 웹 크롤링에서 가장 흔하게 접하는 방식은 파이썬의 Beautiful Sourp와 Selenium이다. 

전자의 경우 request를 날려서 전달된 response body의 웹 사이트의 데이터를 가지고 하는 방식이다. 하지만 이런 경우 서버사이드 렌더링이 되어 있는 웹사이트는 원하는 데이터들이 있겠지만, 클라이언트 사이드 렌더링을 하거나 이벤트에 따라서 동적으로 구성되는 웹사이트일 경우에는 제대로 진행할 수가 없다.따라서 후자인 Selenium으로 크롤링 하는 방법을 적어보자 한다.


<br/>

## Selenium 이란?

Selenium이란 다양한 브라우저 및 플랫폼에서 웹앱을 위한 자동화 테스트 프레임워크이다. Java, C#, Python 등의 여러 프로그래밍 언어에서 셀레니움 테스트 스크립트를 작성할 수 있다. 

Selenium software는 한개의 도구가 아니라 소프트웨어 집합이라 볼수 있다. 각각은 집단의 다른 테스트 필요에 따라 사용된다. 참고로 우리가 여기서 사용할 것은 WebDriver이다. 

- Selenium Integrated Development Environment (IDE)
- Selenium Remote Control (RC)
- WebDriver
- Selenium Grid

 ![SeleniumSuite](https://www.guru99.com/images/SeleniumSuite.png)


<br/>

## Selenium 설치 및 준비

Selenium의 WebDriver를 사용할 것인데 각각의 브라우저의 WebDriver은 다음과 같다.

| 브라우저    | WebDriver Download URL                                       |
| ----------- | ------------------------------------------------------------ |
| 크롬        | https://chromedriver.chromium.org/downloads                  |
| 파이어 폭스 | https://github.com/mozilla/geckodriver                       |
| 엣지        | https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/ |
| 사파리      | https://developer.apple.com/documentation/webkit/testing_with_webdriver_in_safari |

여기서 가장 많이 쓰는 크롬으로 할 것이다. 위의 주소에서 webdriver를 자신이 원하는 경로에 다운 받는다.

그다음 selenium을 설치한다.

```bash
conda install selenium		# 아나콘다를 이용하여 파이썬을 설치했을 경우
pip install selenium			# 아나콘다 미설치 또는 위 방법이 안될 때
```

그 다음 파이썬 파일을 하나 만들어서 아래와 같이 써주면 사용준비가 완료 된 것이다. 참고로 여기서는 파이썬3를 사용한다.

```python
from selenium import webdriver
browser = webdriver.Chrome("/Users/.....webdriver/path/chromedriver.exe")
```



> MacOS 에서 할 경우 **Error: “chromedriver” cannot be opened because the developer cannot be verified. Unable to launch the chrome browser**  같은 경우가 생길 수 있다. 그럴 때에는 System Preferences > Security & privacy 에서 설정하면 되는데 자세한 것은 아래 링크를 참고한다.
>
> https://stackoverflow.com/questions/60362018/macos-catalinav-10-15-3-error-chromedriver-cannot-be-opened-because-the-de


<br/>

## Selenium 사용법

#### 웹사이트 접속

```python
import time
from selenium import webdriver

driver = webdriver.Chrome('/path/to/chromedriver') 
driver.get("www.abc.com")
time.sleep(5) # Let the user actually see something!

search_box = driver.find_element_by_name('q')
search_box.send_keys('ChromeDriver')
search_box.submit()


menu = driver.find_elements_by_css_selector('#lnbMenu > div.inner_lnb > ul > li')

```


<br/>

### css selector로 1개, 1개 이상의 엘리먼트를 선택하기

```python
# find_element_by_css_selector는 1개만 선택한다.
driver.find_element_by_css_selector('.info .name')

# find_elements_by_css_selector는 1개 이상을 선택한다.
menu = driver.find_elements_by_css_selector('#lnbMenu > div.inner_lnb > ul > li') 
```


<br/>

### 엘리먼트의 속성을 가져오기

```python
someElement = driver.find_element_by_css_selector('#goodsList')

# driver 뿐만 아니라 find한 결과에서도 다시 find_element...가 가능하다.
item_img = someElement.find_element_by_css_selector('.thumb img')

# get_attribute로 해당 속성을 가져올 수 있다.
item_img_path = item_img.get_attribute('src')
someElementText = someElement.get_attribute('innerText')
someElementText = someElement.get_attribute('innerHtml')
```


<br/>

### click하기

```python
# 메뉴 li 엘리먼트가 여러개 있고, 해당 li를 클릭했을 때 해당 메뉴로 이동한다고 가정한다.
menu = driver.find_elements_by_css_selector('#lnbMenu > div.inner_lnb > ul > li') 

# 이런식으로 파이썬을 활용해서 순회할 수 있다.
for one in menu[0:len(menu)-1]:
  one.click()
```

위의 있는 메서드들만 활용해도 어느정도는 크롤링을 쉽게 할수 있으며 테스팅 프레임워크였기 때문에 테스팅도 동일하게 가능하다. 









참고 출처

https://www.guru99.com/introduction-to-selenium.html    
https://m.blog.naver.com/PostView.nhn?blogId=kiddwannabe&logNo=221259054433&proxyReferer=https:%2F%2Fwww.google.com%2F