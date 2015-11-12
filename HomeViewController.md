# HomeViewController

SuperClass : BAViewController

## Description

## Properties
    NSMutableArray              *articles
> HomeViewController에 나타날 뉴스기사(Article)을 가진다.
    CGSize                      screenSize

    UIScrollView                *mainScrollView

    UITapGestureRecognizer      *tapRecognizer

    UIButton                    *moreArticleBtn

    UIView                      *subArticleContainerView

    BAWebViewController         *articleDetailViewController

    MainArticleView             *mainArticleView

    int currOffset

    int totalArticleCount

## Initialize 

 `- (instancetype)init`
> 