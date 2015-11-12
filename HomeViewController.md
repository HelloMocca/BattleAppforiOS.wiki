SuperClass : [BAViewController](https://github.com/HelloMocca/BattleAppforiOS/wiki/BAViewController)

## Description

## Specification
1. 1개의 메인기사와 4개 이상의 서브기사를 가진다.
2. View More Articles 버튼으로 추가로 5개의 기사를 보여준다.
3. 서버로부터 요청 한번에 20개의 기사를 가져온다.(JSON Type)
4. 네비게이션바는 보이지 않는다.

## Properties
    NSMutableArray              *articles
> HomeViewController에 나타날 뉴스기사(Article)의 배열.
    CGSize                      screenSize

    UIScrollView                *mainScrollView

    UITapGestureRecognizer      *tapRecognizer

    UIButton                    *moreArticleBtn

    UIView                      *subArticleContainerView

### [BAWebViewController](https://github.com/HelloMocca/BattleAppforiOS/wiki/BAViewController)
)         *articleDetailViewController

    MainArticleView             *mainArticleView

    int currOffset

    int totalArticleCount

## Initialize 

 `- (instancetype)init`
> 