# 1. GitHub Actions란?

> https://docs.github.com/ko/actions/about-github-actions/understanding-github-actions
https://zzsza.github.io/development/2020/06/06/github-action/
> 

GitHub Action은 GitHub에서 제공하는 빌드, 테스트 및 배포 파이프라인을 자동화 할 수 있는 CI/CD 플랫폼.

레포지토리에 대한 Pull Request를 빌드 및 테스트하거나 merge된 Pull Request를 프로덕션에 배포하는 워크플로우를 만들 수 있음.

## 1.1 핵심 개념
### 1.1.1 워크플로우
**하나 이상의 작업을 실행**할 구성 가능한 **자동화된 프로세스**. 

레포지토리의 `.github/workflows` 디렉토리에 체크인 된 `YAML` 파일에서 정의됨. 레포지토리의 이벤트로 트리거 될 때 실행되거나 수동으로 또는 특정 일정에 따라 트리거될 수 있음.

워크플로우에는 다음과 같은 **기본 구성 요소**가 포함되어야 한다.

- 워크플로우를 트리거하는 하나 이상의 이벤트
- 하나 이상의 작업을 포함해야 함. 각 작업은 실행기(runner machine)에서 실행되고, 하나 이상의 일련의 단계(Steps)를 실행함.
- 각 단계는 직접 정의한 스크립트를 실행하거나, 액션(워크플로우를 간소화 할 수 있는 재사용 가능한 확장)을 실행할 수 있음.

**워크플로우 트리거**

워크플로우 트리거란 워크플로우를 실행하게 하는 아래의 이벤트이다. 

- 레포지토리에서 발생하는 이벤트
- GitHub 외부에서 발생하고 GitHub에서 `repository_dispatch` 이벤트를 트리거하는 이벤트
- 예약된 시간
- 수동

### 1.1.2 이벤트

워커플로우의 **실행을 트리거**하는 **레포지토리의 특정 활동.**

예로, 누군가 Pull Request를 만들거나, 이슈를 열거나, 푸쉬할 때 이벤트가 발생할 수 있음.

### 1.1.3 작업(jobs)

**작업**은 **동일한 실행기**(워크플로우를 실행하는 서버)에서 실행되는 **워크플로우의 단계 집합**이다. 각 단계는 실행되는 셸 스크립트 또는 실행되는 작업이다. 

다른 작업들에 대해 의존 관계(순차적 실행)를 가질 수 있고, 독립적으로 병렬 실행(디폴트)도 가능하다.

# 2. 워크플로우 만들기

> https://docs.github.com/ko/actions/writing-workflows/quickstart  
> https://docs.github.com/ko/actions/use-cases-and-examples/building-and-testing/building-and-testing-swift  


## 2.1. 스크립트 파일 생성하기

GitHub 레포지토리의 `.github/workflows` 디렉토리에 `[워크플로우 이름].yml` 이라는 워크플로우 파일을 생성한다.

> GitHub 레포지토리의 `+` 버튼 → `Create new file` 후 파일이름 지정하면 됨.
> 

> **Note**
GitHub가 레포지토리에서 GitHub Actions 워크플로우를 검색하려면 `.github/workflows`라는 디렉토리에 워크플로우 파일을 저장해야 함.

워크플로우 파일에 원하는 이름을 지정할 수 있지만, 확장명은 `.yml`, `.yaml` 을 사용해야 함.
> 

## 2.2. 워크플로우 생성하기
GitHub에서는 워크플로우 템플릿을 제공함. 제공되는 템플릿 외에도 자신만의 워크플로우를 만드는것도 가능함!
<img src="https://github.com/user-attachments/assets/0ba7a21e-4969-436f-855e-f90156945ad6" width=60%>

---
<img src="https://github.com/user-attachments/assets/424a9751-0f7f-4cae-8187-a60510a94f4b" width=70%>

현재 iOS 프로젝트에 CI를 적용하는것이 목적이므로 `Continuous intergration` 카테고리를 선택 후 `iOS` 를 선택!


> 💡 iOS 워크플로우 템플릿과 Swift 워크플로우 템플릿의 차이점?
>
> 위 사진에는 iOS 템플릿도 있고, Swift 템플릿도 있음!
> **Swift CI 템플릿**
>
> - 사용 목적: Swift로 작성된 모든 플랫폼에서 동작하는 코드를 테스트 할 때 사용됨.
> - 지원 플랫폼: macOS와 Linux 환경
> - 사용 예시: 순수 Swift 코드 라이브러리등과 같이 iOS 이외의 플랫폼에서도 사용되는 프로젝트에 적합
>
> **iOS 템플릿**
>
> - 사용 목적: iOS 앱과 iOS SDK에서 동작하는 코드에 특화된 빌드와 테스트에 사용
> - 지원 플랫폼: macOS 환경에서만 실행됨. iOS 시뮬레이터를 사용해 테스트 진행 가능.
> - 사용 예시: 실제 iOS앱, iOS용 프레임워크 또는 특정 기기에서만 동작하는 코드의 빌드 및 테스트에 적합.
> - 특징:  
>    - Xcode 및 iOS 시뮬레이터 설정이 포함되어 있어 iOS 전용 기능을 사용하는 프로젝트에 유용.  
>    - Swift 템플릿과 달리, `xcodebuild`와 같은 Xcode 관련 명령어를 통해 빌드 및 테스트를 수행함.


## 2.3. 스크립트 작성하기

제공되는 템플릿에는 기본적으로 아래와 같이 yaml 스크립트가 작성되어 있음.

> YAML에 대한 설명은 아래 레퍼런스 참고  
https://learnxinyminutes.com/docs/yaml/  
https://inpa.tistory.com/entry/YAML-%F0%9F%93%9A-yaml-%EA%B0%9C%EB%85%90-%EB%AC%B8%EB%B2%95-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0-%F0%9F%92%AF-%EC%B4%9D%EC%A0%95%EB%A6%AC  
https://sujinnaljin.medium.com/ci-cd-github-actions-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-xcode-build-test-%EC%9E%90%EB%8F%99%ED%99%94-73b90a3dcc65
> 

```yaml
# GitHub의 Action 탭에서 보여질 워크플로우의 이름. 
name: iOS starter workflow

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build:
    name: Build and Test default scheme using any available iPhone simulator
    runs-on: macos-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Set Default Scheme
        run: |
          scheme_list=$(xcodebuild -list -json | tr -d "\n")
          default=$(echo $scheme_list | ruby -e "require 'json'; puts JSON.parse(STDIN.gets)['project']['targets'][0]")
          echo $default | cat >default
          echo Using default scheme: $default
      - name: Build
        env:
          scheme: ${{ 'default' }}
          platform: ${{ 'iOS Simulator' }}
        run: |
          # xcrun xctrace returns via stderr, not the expected stdout (see https://developer.apple.com/forums/thread/663959)
          device=`xcrun xctrace list devices 2>&1 | grep -oE 'iPhone.*?[^\(]+' | head -1 | awk '{$1=$1;print}' | sed -e "s/ Simulator$//"`
          if [ $scheme = default ]; then scheme=$(cat default); fi
          if [ "`ls -A | grep -i \\.xcworkspace\$`" ]; then filetype_parameter="workspace" && file_to_build="`ls -A | grep -i \\.xcworkspace\$`"; else filetype_parameter="project" && file_to_build="`ls -A | grep -i \\.xcodeproj\$`"; fi
          file_to_build=`echo $file_to_build | awk '{$1=$1;print}'`
          xcodebuild build-for-testing -scheme "$scheme" -"$filetype_parameter" "$file_to_build" -destination "platform=$platform,name=$device"
      - name: Test
        env:
          scheme: ${{ 'default' }}
          platform: ${{ 'iOS Simulator' }}
        run: |
          # xcrun xctrace returns via stderr, not the expected stdout (see https://developer.apple.com/forums/thread/663959)
          device=`xcrun xctrace list devices 2>&1 | grep -oE 'iPhone.*?[^\(]+' | head -1 | awk '{$1=$1;print}' | sed -e "s/ Simulator$//"`
          if [ $scheme = default ]; then scheme=$(cat default); fi
          if [ "`ls -A | grep -i \\.xcworkspace\$`" ]; then filetype_parameter="workspace" && file_to_build="`ls -A | grep -i \\.xcworkspace\$`"; else filetype_parameter="project" && file_to_build="`ls -A | grep -i \\.xcodeproj\$`"; fi
          file_to_build=`echo $file_to_build | awk '{$1=$1;print}'`
          xcodebuild test-without-building -scheme "$scheme" -"$filetype_parameter" "$file_to_build" -destination "platform=$platform,name=$device"

```

- 워크플로우를 위한 YAML 문법
    
    > https://docs.github.com/ko/actions/writing-workflows/workflow-syntax-for-github-actions#jobs
    > 
    - `name`
        
        깃헙의 액션 탭에서 보여질 워크플로우의 이름을 의미. 만약 `name` 을 빠뜨린다면, 깃헙은 레포지토리의 루트에 관련된 워크플로우 파일 경로를 표시함.
        
    - `run-name`
        - 액션 탭에서 워크플로우의 리스트에서 워크플로우의 런네임을 보여준다.
        `run-name`이 생략되거나 공백만 포함된 경우, 해당 이벤트에 맞게 자동으로 설정된다.
        예를 들어, `push`나 `pull-request` 이벤트에 의해 트리거된 워크플로우의 경우 커밋 메시지나 풀 리퀘스트 제목으로 설정된다.
        - 이 값은 표현식을 포함할 수 있으며, `github`과 `inputs` 컨텍스트를 참조할 수 있다.
        - 예시
            - `github.actor`는 현재 워크플로우를 실행한 사용자의 아이디를 반환함.
            - `inputs.deploy_target`은 사용자가 정의한 입력값(`deploy_target` - 배포타겟)을 참조한다.
            
            ```yaml
            run-name: Deploy to ${{ inputs.deploy_target }} by @${{ github.actor }}
            
            ```
            
            ```yaml
            name: GitHub Actions Demo
            run-name: ${{ github.actor }} is testing out GitHub Actions 🚀
            on: [push]
            jobs:
              Explore-GitHub-Actions:
                runs-on: ubuntu-latest
                steps:
                  - run: echo "🎉 The job was automatically triggered by a ${{ github.event_name }} event."
            #      ...
            ```
            
            
        ![image](https://github.com/user-attachments/assets/20e0b988-a992-44ed-bcd6-78014a737701)

            
    - `on`
        
        특정 이벤트가 발생할 때 워크플로우를 자동으로 실행할 수 있도록 설정하는 역할. 
        
        하나 또는 여러 개의 이벤트로 워크플로우를 트리거 하거나, 일정에 따라 실행되도록 설정할 수 있음. 특정 파일, 태그 또는 브랜치 변경 시에만 워크플로우가 실행되도록 제한하는 옵션도 있음. 
        
        - **단일 이벤트 사용 옵션**
        아래와 같이 설정하면, 레포지토리의 모든 브랜치에 `push` 발생 시 워크플로우가 실행됨.
            
            ```yaml
            on: push
            ```
            
        - **여러 이벤트 사용**
        하나의 이벤트 또는 여러 이벤트를 지정할 수 있음. 여러 이벤트 지정 시 그 중 하나라도 발생하면 워크플로우가 트리거되고, 여러 이벤트가 동시에 발생하면 여러 개의 워크플로우 실행이 시작됨.
        - **액티비티 유형 사용**
            - 일부 이벤트는 워크플로우 실행 시점을 세부적으로 설정할 수 있는 액티비티 유형을 제공함. `on.<event_name>.types` 를 사용해 워크플로우를 실행할 이벤트 액티비티 유형을 정의.
            - 예를 들어, `issue_comment` 이벤트는 `created`, `edited`, `deleted`라는 액티비티 유형을 가지고 있음.
            - 아래와 같이 `label` 이벤트에 대해 `created` 유형을 지정하면, 라벨이 생성될 때만 워크플로우가 실행되고 수정되거나 삭제될 때는 실행되지 않음.
                
                ```yaml
                on:
                  label:
                    types:
                      - created
                ```
                
            - 여러 개의 액티비티 유형을 지정하면 그 중 하나라도 발생 시 워크플로우가 트리거됨. 만약 여러 트리거 액티비티 유형이 동시에 발생하면, 여러 개의 워크플로우 실행이 시작됨.
            - 아래의 워크플로우는 이슈가 열리거나 라벨이 추가될 때 실행됨. 만약 두 개의 라벨이 추가된 상태에서 이슈가 열리면, `opened` 이벤트 하나와 `labeled` 이벤트 두 개가 발생해 총 세 번의 워크플로우가 실행됨.
                
                ```yaml
                on:
                  issues:
                    types:
                      - opened
                      - labeled
                
                ```
                
        - **필터 사용**
            
            일부 이벤트는 워크플로우 실행 조건을 세부적으로 제어할 수 있는 필터를 제공함.
            
            - 예를 들어, `push` 이벤트에는 `branches` 필터가 있어 특정 브랜치에 `push`가 발생할 때만 워크플로우를 실행하도록 할 수 있음.
                
                ```yaml
                on:
                    push:
                        branches:
                            - main
                            - 'releases/**'
                ```
                
        - **여러 이벤트에서 액티비티 유형과 필터 사용**
            
            여러 이벤트에 액티비티 유형이나 필터를 지정하고자 할 때는 각 이벤트를 개별적으로 설정해야 하며, 구성 없이 사용하는 이벤트도 콜론을 붙여 명시해야 함.
            
            - 예를 들어, 아래와 같은 워크플로우 설정은 다음의 경우에 실행됨.
                - 라벨이 생성될 때
                - `main` 브랜치에 `push`가 발생될 때
                - GitHub Pages 활성화 브랜치에 `push` 가 발생할 때
            
            ```yaml
            on:
              label:
                types:
                  - created
              push:
                branches:
                  - main
              page_build:
            
            ```
            

목표는 `develop` 브랜치로 push 하면 build & test 실행시키기이므로 아래와 같이 CI 스크립트를 작성하였다.

```yaml
# GitHub의 액션 탭에서 표시되는 워크플로우의 이름
name: Build and Test

on:
  # develop 브랜치에 push 나 pull request 이벤트가 일어났을때 해당 workflow를 트리거
  push:
    branches: [ chore/githubAction ]
  pull_request:
    branches: [ chore/githubAction ]

# workflow의 실행은 하나 이상의 job으로 구성 됨. 여기서는 "build" 라는 single job 으로 구성
jobs:
  build:
    runs-on: macos-15
    # Step은 job의 일부로 실행될 일련의 task들을 나타냄
    steps:
    # uses 키워드를 통해 Github Actions에서 기본으로 제공하는 액션을 사용 가능. 아래 액션은 repository 에 체크아웃하는 것
    - uses: actions/checkout@v4
    
    # 해당 가상 머신 환경에서의 가용 Xcode 버전을 출력
    - name: List available Xcode versions
      run: ls /Applications | grep Xcode

    # 현재 Xcode 버전 출력
    - name: Show current version of Xcode
      run: xcodebuild -version

    # Xcode 버전 직접 설정 후 확인
    - name: Set up Xcode version
      run: |
        sudo xcode-select -s /Applications/Xcode_16.0.app/Contents/Developer
        xcodebuild -version
        
    # shell 이용해서 command 수행
    - name: Build the project 🛠
      run: |
        xcodebuild clean build -project Popcorn-iOS.xcodeproj -scheme Popcorn-iOS -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest' -skipPackagePluginValidation -skipMacroValidation
    
    - name: Run tests 🧪
      run: |
        xcodebuild test -project Popcorn-iOS.xcodeproj -scheme Popcorn-iOS -destination 'platform=iOS Simulator,name=iPhone 16,OS=latest' -skipPackagePluginValidation -skipMacroValidation

```

**쉘 커맨드 부분의 설명**

- `xcodebuild` : Xcode 프로젝트 및 워크스페이스의 build, query, analyze, test, archive 작업을 수행할 수 있는 커맨드.
    - `clean`: 이전 빌드 데이터(build products 및 intermediate 파일)를 build root(SIMROOT)에서 제거하는 옵션
        - `build products`: 빌드가 완료된 후 생성된 최종 산출물(예: 실행 파일, 라이브러리 등)을 의미. 빌드 결과물은 `Build Products` 디렉터리에 저장됨.
        - `intermediate 파일`: 컴파일러와 링커가 빌드 중에 생성하는 임시 파일(예: 오브젝트 파일, 중간 코드 등)
        - `build root(SIMROOT)`: 빌드 제품과 임시 파일을 포함한 모든 빌드 아티팩트가 저장되는 루트 디렉터리
        - **clean 옵션을 설정하는 이유**: 종속성, 파일 경로, 환경 변수 등에 변경이 발생한 경우 예상치 못한 오류가 발생할 수 있으므로, 이전 빌드의 결과물이나 캐시를 삭제하여 예상치 못한 오류 발생을 방지하기 위함.
    - `build`, `test`
        - `build` : 지정된 프로젝트나 워크스페이스를 빌드하는 명령어. 코드가 컴파일되고 링크되어 최종 실행 파일 또는 라이브러리가 생성됨.
        - `test` : 지정된 테스트 스킴을 실행하여 테스트 수행. 이 옵션은 `build`를 포함하여 실행되므로, 테스트 실행시에는 별도로 `build` 호출할 필요 없음
- `-project`: 프로젝트명을 확장자까지 입력
- `-scheme`: Xcode의 스킴은 프로젝트나 워크스페이스의 빌드, 실행, 테스트, 아카이브 등에 필요한 설정을 그룹화 한 것. 스킴을 통해 특정 빌드 구성이나 런타임 설정을 선택 가능.
- `-destination`: 빌드 시 사용할 플랫폼, 기기 명, iOS 버전 명시