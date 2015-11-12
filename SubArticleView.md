SuperClass: [BAArticleView](https://github.com/HelloMocca/BattleAppforiOS/wiki/BAArticleView)  

## Description  
Home화면에서 서브기사를 출력하는 Custom View.  

## Specification  
1. 가로로 긴 tableViewCell의 형태를 띄도록한다.  
2. 좌우측의 padding은 5로 한다.  
3. ImageView는 좌측에 위치하도록 한다.  
4. ImageView의 사이즈는 90x60으로 한다.
5. ImageView와 titleView의 간격은 5로 한다.
6. 기사제목의 폰트 스타일은 bold, 크기는 16으로 한다.
7. 기사제목의 텍스트 색상은 whiteColor로 한다.
8. 기사제목은 최대 2줄이며 2줄을 넘어갈 경우 '...'을 표기한다.  
9. 작성자와 작성일을 포함하는 View의 스타일은 기존 BAArticleView와 동일하도록 한다.

## BAArticleView Override 메서드  
\- (void)setFrame:(CGRect)frame  
> SubArticleView Spec에 맞도록 subView들의 Frame을 설정한다.  