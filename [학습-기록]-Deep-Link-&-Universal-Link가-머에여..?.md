> https://docs.tosspayments.com/resources/glossary/deep-link
https://juneyr.dev/universal-link
> 

# Deep Link

URL을 이용해 앱 내부의 특정 화면으로 이동하는 기술. 

토스를 예로 들면, 

- 사용자가 온라인 쇼핑몰에서 결재 수단으로 토스 페이 선택
- 아래 사진의 왼쪽 화면이 나옴.
- **다음** 버튼을 누르면 토스 앱의 결제 페이지로 이동함.  

<img width="1502" alt="image" src="https://github.com/user-attachments/assets/b5280950-665f-436b-9222-5ac08ecab497" />  

## 딥 링크의 종류

1. `default depp link`
    유저가 이미 앱을 설치했을 때만 원하는 화면(토스 결제 페이지)으로 이동함.  
    앱이 없는 경우는 에러를 띄우는데, 이때 앱스토어로 이동할건지 웹에서 남을건지 구현은 **개발자의 몫**
    
    
2. `deferred deep link`
    
    앱이 깔려 있지 않은 유저를 앱 스토어로 이동시킨 후, 원하는 화면으로 이동시키는 방법.
    
    이는 firebase 같은 딥링킹 솔루션으로만 가능함.
    

## Custom Scheme

> https://developers.naver.com/docs/utils/mobileapp/  
> https://developer.mozilla.org/ko/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL  

### URL Scheme
![image 1](https://github.com/user-attachments/assets/5463b7a2-eb80-4d70-9daf-2132d19b4b78)


URL Scheme에 대해 먼저 알아보자면, 위 사진처럼 URL의 첫 번째 부분이 URL Scheme이다.

이는 브라우저가 리소스를 요청하는 데 사용해야 하는 프로토콜을 나타낸다.

### App Scheme

URL의 Scheme에 앱을 지정하여 앱과 연결하는 개념.

아래 URL은 네이버에서 제공하는 Custom URL이다.

```
naversearchapp://{명령어}?{파라미터}={옵션}&version={버전}
```

푸시 메시지를 통해 특정 앱으로 이동할 수 있는 이유는, App Scheme을 이용해 특정 앱의 원하는 화면으로 이동할 수 있기 때문.
<img width="1408" alt="image 2" src="https://github.com/user-attachments/assets/917a743d-4425-4cfc-af8c-b4ce5770e26e" />


커스텀 스킴은 가장 오래되고 널리 사용되는 딥 링크 유형중 하나. AOS, iOS 모두 사용할 수 있음.

커스텀 스킴은 **앱 링크**, **URI 스킴**으로도 불림.

커스텀 스킴은 URL과 마찬가지로, **앱 스킴**, **호스트**, **패스**, **쿼리 파라미터**로 구성되어 있음. 

- 앱 스킴: 이동하고 싶은 특정 앱
- path: 앱에서 들어가고 싶은 페이지

**커스텀 스킴의 문제점**

- 서로 다른 앱에서 같은 스킴을 사용할수도 있음. (앱이 스킴을 등록할 때 중복 여부를 확인할 수 없기 때문)
    - Android에서는 같은 스킴을 가진 앱이 두 개라면 어떤 앱을 열 지 물어보는 UI가 뜨지만 iOS는 해당 문제를 해결할 방법이 없음.
    - 이러한 문제를 해결하기 위해 iOS에서는 2015년에 `Universal Link`를 출시함.

# Universal Link

Apple이 제공하는 딥 링크 방식으로, `http` 또는 `https` 링크를 앱과 연결함.

기존의 Custom URL Scheme보다 보안성이 높고 유연함.

사용자가 Universal Link를 탭하면, 시스템은 기본 웹 브라우저나 웹사이트를 거치지 않고 **즉시 해당 링크를 앱으로 리디렉션**함. 또한 Universal Link는 일반적인 HTTP / HTTPS 링크이므로, 하나의 URL로 웹사이트와 앱에서 모두 사용 가능.

만약 사용자가 앱을 설치하지 않은 경우, 시스템은 해당 URL을 기본 웹 브라우저에서 열어 웹사이트에서 처리할 수 있도록 함.

앱이 설치되면, 시스템은 **웹 서버에 저장된 파일을 확인하여 해당 웹 사이트가 앱에서 해당 URL을 열도록 허용했는지 검증**함.

이 파일은 **오직 웹사이트 소유자만이 서버에 저장할 수 있으므로**, 웹 사이트와 앱 간의 연결이 안전하게 유지됨.

## 특징

- iOS 9 이상에서 지원.
- `https` 프로토콜을 사용하며, 애플 서머에 도메인을 등록해야 함.
- 사용자가 앱 실행을 원치 않을 경우 Safari에서 열릴 수도 있음.
- 앱이 설치되지 않은 경우 웹 페이지로 연결됨. (기본적으로 fallback이 존재)

## 설정 방법

자세한 내용은 개발 기록([앱의 특정 페이지를 공유하려면? Universal Link!](https://www.notion.so/Universal-Link-1a7b725a066580ee930cc3b3f5cc481d?pvs=21) ) 참고!

### 1. 애플 서버에 앱과 도메인 연동

도메인 루트 경로에 `apple-app-site-association (AASA)` 파일 배포

iOS 개발자는 AASA 파일을 생성하고, 서버 개발자에게 전달한다.

서버 개발자는 웹 서버의 **루트 디렉토리** 혹은 `.well-known/` 디렉토리에 파일을 저장해야 함.

JSON 형식이지만 확장자는 JSON으로 지정하면 안됨!!

**`Content-Type: application/json`**

```json
{
  "applinks": {
      "details": [
           {
             "appIDs": [ "[Team_Developer_ID]", "[Bundle_ID]" ],
             "components": [
               {
                  "#": "no_universal_links",
                  "exclude": true,
                  "comment": "Matches any URL whose fragment equals no_universal_links and instructs the system not to open it as a universal link"
               },
               {
                  "/": "/buy/*",
                  "comment": "Matches any URL whose path starts with /buy/"
               },
               {
                  "/": "/help/website/*",
                  "exclude": true,
                  "comment": "Matches any URL whose path starts with /help/website/ and instructs the system not to open it as a universal link"
               }
               {
                  "/": "/help/*",
                  "?": { "articleNumber": "????" },
                  "comment": "Matches any URL whose path starts with /help/ and which has a query item with name 'articleNumber' and a value of exactly 4 characters"
               }
             ]
           }
       ]
   },
   "webcredentials": {
      "apps": [ "ABCDE12345.com.example.app" ]
   }
}
```

- `components`: Universal Link에서 제외하거나 포함할 특정 URL 패턴을 정의.
    - `comment`: 단순 설명. 동작에는 영향을 주지 않음.
    - `"#": "no_universal_links"` : Universal Link에서 제외하거나 포함할 특정 URL 패턴을 정의.
        
        예) [`https://example.com/page#no_universal_links`](https://example.com/page#no_universal_links) → 웹에서만 열리고 앱으로 이동하지 않음.
        
    - `/`: 특정 경로 포함
        
        

### 2. Xcode에서 Associated Domains 설정

- `Signing & Capabilities` 에서 `Associated Domains` 추가
- `applinks:example.com` 형태로 등록

...