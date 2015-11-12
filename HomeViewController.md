SuperClass : [BAViewController](https://github.com/HelloMocca/BattleAppforiOS/wiki/BAViewController)

## Description

## Specification
1. 1개의 메인기사와 4개 이상의 서브기사를 가진다.
2. View More Articles 버튼으로 추가로 5개의 기사를 보여준다.
3. 서버로부터 요청 한번에 20개의 기사를 가져온다.(JSON Type)
4. 네비게이션바는 보이지 않는다.

## Properties
NSMutableArray              *articles
>HomeViewController에 나타날 뉴스기사(Article)의 배열.

CGSize                      screenSize
>mainScreen의 size값

UIScrollView                *mainScrollView
>HomeViewController의 rootView의 subView로서 mainArticleView와 subArticleContainerView를 가진다. subArticleContainerView의 크기가 늘어나면 mainScrollView의 사이즈 또한 증가한다.

UIButton                    *moreArticleBtn
>HomeViewController의 rootView의 subView로서 5개의 추가 기사를 요청하는 tap이벤트를 받는다.

UIView                      *subArticleContainerView
>mainScrollView의 subView로서 4개 이상의 SubArticleView를 subView로 가지며 추가 기사가 요청될 경우 view의 height가 늘어난다.

 [BAWebViewController]
(https://github.com/HelloMocca/BattleAppforiOS/wiki/BAViewController)
 *articleDetailViewController
>MainArticleView 또는 SubArticleView에 tap이벤트가 발생할 경우 초기화되는 BAWebViewController를 참조한다.

[MainArticleView](https://github.com/HelloMocca/BattleAppforiOS/wiki/MainArticleView)
  *mainArticleView
>mainScrollView의 SubView로서 메인기사를 보여줄 MainArticleView를 참조한다.

int totalSubArticleCount
>현재까지 화면에 출력된 서브 기사 수에 대한 값을 가진다.

## Initialize 

\- init
`return: HomeViewController instance`
> superClass의 init을 수행하며 screenSize값과 totalSubArticleCount에 대한 초기화를 수행한다.

\- view