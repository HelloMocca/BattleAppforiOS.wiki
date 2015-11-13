SuperClass: [BAPlayerSearchViewController](https://github.com/HelloMocca/BattleAppforiOS/wiki/BAPlayerSearchViewController)  

## Description
플레이어를 검색하는 기능을 제공하는 BAPlayerSearchViewController의 SubClass로서 선수를 선택하였을때의 이벤트를 처리하는 ViewController 역할을 담당.  
선수를 선택하면 PlayerInfoViewController를 해당 선수로 초기화하여 navigation controller에 push 한다.  


## BAPlayerSearchViewController Override method

\- (void)viewDidLoad  
> BAPlayerSearchViewControllerd에서 플레이어 선택시 발생하는 이벤트 처리를 위임하는 delegate를 self로 설정하여 해당 클래스에서 처리하도록 한다.  

\- (void)didReceiveMemoryWarning  
>


## PlayerTableSelectDelegate delegate method  
\- (void)selectPlayer:(Player *)player  
> 새로운 PlayerInfoViewController를 생성하고 선택된 player로 초기화.  
> 생성된 PlayerInfoViewController 인스턴스를 navigation controller에 push하여 View 전환.  