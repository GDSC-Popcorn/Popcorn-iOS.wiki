# 1. UICollectionView 기초
> https://developer.apple.com/library/archive/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/CollectionViewBasics/CollectionViewBasics.html#//apple_ref/doc/uid/TP40012334-CH2-SW1

## UICollectionView 관련 객체들의 협력
> **컬렉션 뷰와 관련된 핵심 객체들 간의 관계**  
>
> <img src="https://github.com/user-attachments/assets/791889c9-6f9d-42e5-8603-871cfbaec31c" width=80%>

### 최상위 포함과 관리
- `UICollectionView`: 컬렉션 뷰의 보이는 영역을 정의. 레이아웃 객체로부터 받은 레이아웃 정보를 기반으로 데이터를 표시하는 역할.
- `UICollectionViewController`: 컬렉션 뷰에 대한 뷰 컨트롤러 수준의 관리 지원을 제공함. 선택적으로 사용.
### 컨텐츠 관리
- `UICollectionViewDataSource`: `DataSource` 객체는 컬렉션 뷰와 관련된 가장 중요한 객체이며, 반드시 제공해야 함. 데이터 소스는 컬렉션 뷰의 컨텐츠를 관리하고, 그 컨텐츠를 보여주기 위한 뷰를 생성함.
- `Delegate` 객체는 뷰의 행동을 커스텀할 수 있게 해줌. 또한 사용자의 선택을 추적하는 것 처럼 컬렉션 뷰로부터 관심있는 메시지를 개발자가 가로채도록 해줌.
### Presentation
- `UICollectionReusableView`: 컬렉션 뷰에서 사용하는 **recycle** 매커니즘을 지원함. 컬렉션 뷰에서 표시될 모든 뷰들은 반드시 `UICollectionReusableView` 클래스의 인스턴스여야 함.
- `UICollectionViewCell`: 메인 데이터 아이템을 위한 재사용 가능한 뷰.
### Layout
- `UICollectionViewLayout`: `UICollectionViewLayout`의 서브클래스는 레이아웃 객체라고 하며, 컬렉션 뷰 내의 셀과 재사용 뷰에 대한 위치, 크기, 시각적 요소를 정의할 책임이 있음.
    - 레이아웃 과정에서 레이아웃 객체는 `UICollectionViewLayoutAttributes` 클래스의 인스턴스를 생성해 컬렉션 뷰와 셀과 reusableView를 어디에, 어떻게 배치할 지 알려줌.
    - 데이터 아이템이 컬렉션 뷰 내에서 삽입, 삭제, 이동될 때마다 레이아웃 객체는 `UICollectionViewUpdateItem` 클래스의 인스턴스를 받음. 이 클래스의 인스턴스를 직접 생성할 필요는 없음.


- 컬렉션 뷰는 데이터 소스로부터 표시할 셀에 대한 정보를 얻음.
- 레이아웃 객체는 셀들의 위치를 결정하고, 하나 이상의 레이아웃 속성 객체 형태로 해당 정보를 컬렉션 뷰에 전달할 책임이 있음.
- 이후 컬렉션 뷰는 이 레이아웃 정보를 실제 셀(및 기타 뷰)과 결합해 최종 시각적인 표현을 생성함.

# 2. UICollectionViewCompositionalLayout

> https://developer.apple.com/documentation/uikit/uicollectionviewcompositionallayout  
https://developer.apple.com/documentation/uikit/nscollectionlayoutitem  
> https://techblog.gccompany.co.kr/compositional-layout%EA%B3%BC-diffable-datasource%EB%A1%9C-%ED%99%88-%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81%ED%95%98%EA%B8%B0-d80ac0d11edd
> 

## 정의

UICollectionViewCompositionalLayout은 이름 그대로, CollectionView의 Layout의 한 종류이다.
빠르고 유연하고 복잡한 컬렉션 뷰를 구현할 수 있도록 해준다.

## 구성

Compositional Layout은 Item, Group, Section으로 구성되어 있다.

<img src="https://github.com/user-attachments/assets/5b889c5f-8941-4ca1-8767-ac3e2929ba34" width=60%>

### NSCollectionLayoutItem

제공하고자 하는 데이터의 가장 작은 단위를 의미한다.

또한 아이템은 컬렉션 뷰에서 개별 컨텐츠의 크기를 조장하고, 간격을 설정하며, 배열하는 청사진이다.
아이템은 화면에 렌더링되는 단일 뷰를 나타낸다. 일반적으로 아이템은 셀이지만, 헤더, 푸터, 기타 데코레이션 뷰와 같은 supplementaryView가 될 수도 있다.

**아이템이 크기를 지정하는 방법**

각 아이템은 `widthDimension`과 `heightDemension`으로 자신의 크기를 지정한다.

아이템은 자신의 크기를 컨테이너(그룹)에 상대적으로 지정하거나(`.fractional`), 절대값으로 지정하거나(`.absolute`), 런타임에 변경될 수 있는 추정값(`.estimated`)(예. 시스템 글꼴 크기 변경에 따른 값)으로 지정할 수 있다.

아이템을 그룹으로 결합하면 해당 항목들이 서로 어떻게 배열될지 결정할 수 있음.

### NSCollectionLayoutGroup

> **Note**  
그룹은 `NSCollectionLayoutItem`의 **하위 클래스**이므로 아이템처럼 동작한다. 그룹은 다른 아이템 및 그룹과 결합하여 더 복잡한 레이아웃을 구성할 수 있다.
> 

아이템들의 집합을 포함하고, path를 따라 항목을 배치하는 컨테이너.

그룹은 컬렉션 뷰에서 아이템들이 서로 어떤 관계로 배치될지를 결정함. 가로 행, 세로 열, 또는 사용자 정의 배열로 배치할 수 있음. 그룹은 아이템들이 서로 어떻게 렌더링 될지를 결정하는 규칙을 정하지만, 자체적으로 컨텐츠를 렌더링하지 않음.

각 그룹은 `widthDimension`, `heightDimension`으로 자신의 크기를 지정한다. 그룹은 자신의 크기를 컨테이너에 상대적으로 지정하거나, 결정하거나, 실행 시점에 변경될 수 있는 추정값으로 지정할 수 있다.

<img src="https://github.com/user-attachments/assets/65e38ff8-a38c-4e48-a8ff-f28cf7542a56" width=60%>

그룹을 구성한 후, 컬렉션 뷰 레이아웃의 섹션(NSCollectionLayoutSection)을 해당 그룹으로 초기화 해야한다.

### NSCollectionLayoutSection

그룹의 집합들을 결합하여 명확한 시각적 그룹으로 구성하는 컨테이너.

컬렉션 뷰 레이아웃은 하나 이상의 섹션으로 구성됨. 섹션은 레이아웃을 독립된 조각으로 분리하는 방법을 제공함.

각 섹션은 다른 섹션과 동일한 레이아웃을 가질 수도 있고, 서로 다른 레이아웃을 가질 수도 있음. 섹션의 레이아웃은 섹션을 생성할 때 사용된 그룹(NSCollectionLayoutGroup)의 속성에 의해 결정됨.

각 섹션은 다른 섹션과 구별되도록 고유한 배경, 헤더 및 푸터를 가질 수 있다.

### NSCollectionLayoutDimension

> 컬렉션 뷰에서 아이템의 너비나 높이를 나타내는 개별 차원.
LayoutSize를 지정할 때 사용한다.
> 

컬렉션 뷰의 각 아이템은 명시적인 너비와 높이 차원을 가지며, 이를 결합하여 아이템의 크기(NSCollectionLayoutSize)를 정의함.

아이템의 크기는 `absolute`, `estimated`, `fractional value`를 사용해서 표현할 수 있음.

- **절대값(absolute)을 사용하여 아이템의 사이즈를 정의하는 방법**

```swift
let absoluteSize = NSCollectionLayoutSize(widthDimension: .absolute(44),
                                         heightDimension: .absolute(44))
```

위의 예시처럼 44x44 정사각형 크기의 사이즈를 정의해야 할 때 절대값을 사용.

- **추정치(estimated value)를 사용하여 아이템의 사이즈를 정의하는 방법**

```swift
let estimatedSize = NSCollectionLayoutSize(widthDimension: .estimated(200),
                                          heightDimension: .estimated(100))
```

데이터 로드 또는 시스템 폰트 크기 변경 시 처럼 컨텐츠 사이즈가 런타임에서 변할 가능성이 있다면 추정치를 사용.
초기 추정 크기를 제공하여 레이아웃을 잡고, 시스템이 나중에 실제 값을 계산함.

- **비율값(fractional value)를 이용하여 아이템의 사이즈를 정의하는 방법**

```swift
let fractionalSize = NSCollectionLayoutSize(widthDimension: .fractionalWidth(0.2),
                                           heightDimension: .fractionalWidth(0.2))
```

아이템의 컨테이너의 크기에 상대적인 값을 정의할 때 사용함. 이는 비율 기반의 크기 지정에 유용.
컨테이너의 사이즈가 변하면 아이템의 사이즈도 변함.
