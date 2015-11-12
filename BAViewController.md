SuperClass: [UIViewController](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UIViewController_Class/)

## Description  
Battle App 스타일을 가지는 Custom UIViewController.  

## Specification
1. 네비게이션바는 알파값 0.9의 투명도를 가지도록 한다.  

## UIViewController Override 메서드
\- (void)viewDidLoad  
> NavigationBar의 알파값을 세팅하는 applyTransparentBackgroundToTheNavigationBar를 호출한다.  

\- (void)didReceiveMemoryWarning  
  
\- (void)applyTransparentBackgroundToTheNavigationBar:(CGFloat)opacity  
> opacity를 인자로 받아 해당 알파값을 가지는 NavigationBar의 Background를 생성한다.  
