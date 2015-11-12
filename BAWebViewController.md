SuperClass: [BAViewController](https://github.com/HelloMocca/BattleAppforiOS/wiki/BAViewController)

## Description  
링크를 받아 초기화하며 해당 링크의 페이지를 보여주는 WebView를 생성한다.  

## Specification
1. 보여줄 웹 페이지의 link를 받아서 초기화한다.  
2. view가 사라지면 webView를 subview에서 제거하고 sharedURLCache를 제거한다.  

## Properties 
NSString  *link  
> WebView에 띄워줄 페이지의 링크.  

UIWebView *webView  
> 웹 페이지를 보여줄 WebView.  
