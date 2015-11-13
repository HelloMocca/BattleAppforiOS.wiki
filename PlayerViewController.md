SuperClass: [BAPlayerSearchViewController](https://github.com/HelloMocca/BattleAppforiOS/wiki/BAPlayerSearchViewController)  

## Description
플레이어를 검색하는 기능을 제공하는 BAPlayerSearchViewController의 SubClass로서 선수를 선택하였을때의 이벤트를 처리하는 ViewController 역할을 담당.  선수를 선택하면 PlayerInfoViewController를 해당 선수로 초기화하여 navigation controller에 push 한다.  


## BAPlayerSearchViewController Override method

\- viewDidLoad  
>

\- (void)didReceiveMemoryWarning  
>


## PlayerTableSelectDelegate delegate method  
\- (void)selectPlayer:(Player *)player  
>