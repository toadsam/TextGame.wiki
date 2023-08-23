# Program
## 변수선언 
<details>
<summary>class Program - 변수선언</summary>
<div markdown="1">

  ```c#
        private static Character player;        //plyer선언
        private static Inventory ironarmor;     //무쇠갑옷 선언
        private static Inventory oldsword;      //낡은검 선언
        private static Inventory trainingarmor; //훈련갑옷 선언
        private static Inventory spartanarmor;  //스파르타갑옷 선언
        private static Inventory bronzeaxe;     //청둥도끼 선언
        private static Inventory spartaspear;   //스파르타창 선언
        private static Inventory meat;          //고기 선언
        private static Inventory computer;      //컴퓨터 선언
        static List<Inventory> Item = new List<Inventory>();       //플레이어가 가지고 있는 아아템 리스트
        static List<Inventory> StoreItem = new List<Inventory>();  //상점아이템 리스트
        static Random random;                                      //랜덤
        static bool isWin = true;                                  //던전을 클리어 했는지 여부
        static int totalAtk;                                       //플레이어의 총합 공격력
        static int totalDef;                                       //플레이어의 총합 방어력
        static int totoalHP;                                       //플레이어의 총합 체력
        static int preTotalHP;                                     //플레이어의 이전총합 체력
        static int preTotalGold;                                   //플레이어의 이전총합 골드
        static int totalGold;                                      //플레이어의 총합 골드

  ```
</div>
</details>  

## Main 메서드 
<details>
<summary>class Program - Main</summary>
<div markdown="1">

  ```c#
        static void Main(string[] args)
        {
            GameDataSetting();  //초기데이터 셋팅 메서드
            DisplayGameIntro()  //게임 초기화면호출 메서드          
        }

  ```
</div>
</details>  

## 1. GameDataSetting()
<details>
<summary>class Program - Main - GameDataSetting() </summary>
<div markdown="1">

  ```c#
            //초기 플레이어와 아이템의 능력을 설정하고 아이템은 Item과 StoreItem 리스트에 넣기
            player = new Character("재훈재훈", "전사", 1, 10, 5, 100, 1500);
            ironarmor = new Inventory("무쇠갑옷", "방어력 + ", 5, "무쇠로 만들어져 튼튼한 갑옷입니다.",false);
            trainingarmor = new Inventory("수련자 갑옷", "방어력 + ", 5, "수련에 도움을 주는 갑옷입니다.", false,1000,false);
            spartanarmor = new Inventory("무쇠갑옷", "방어력 + ", 15, "스파르타의 전사들이 사용했다는 전설의 갑옷입니다.", false,3500,false);
            oldsword = new Inventory("낡은 검", "공격력 + ", 2, "쉽게 볼 수 있는 낡은 검 입니다.", false);
            bronzeaxe = new Inventory("청동 도끼", "공격력 + ", 5, "어디선가 사용됐던거 같은 도끼입니다.", false,1500,false);
            spartaspear = new Inventory("스파르타의 창", "공격력 + ", 7, "스파르타의 전사들이 사용했다는 전설의 창입니다.", false,2000,false);
            meat = new Inventory("고기꼬기고기꼬기", "체력 + ", 2000, "고기다. 두고두고 먹을 수 있다. 엄청나다", false, 2, false);
            computer = new Inventory("컴퓨터","방어력 + ",9999,"개발자의 필수품! 필살기다",false,2,false);
            Item.Add(ironarmor);
            Item.Add(oldsword);
            StoreItem.Add(trainingarmor);
            StoreItem.Add(spartanarmor);
            StoreItem.Add(bronzeaxe);
            StoreItem.Add(spartaspear);
            StoreItem.Add(meat);
            StoreItem.Add(computer);
             totalAtk = TotalAbility("공격력 + ", player.Atk);
             totalDef = TotalAbility("방어력 + ", player.Def);
             totoalHP = TotalAbility("체력 + ", player.Hp);         
             totalGold = player.Gold;
             random = new Random();

  ```
</div>
</details>  

## 2. DisplayGameIntro()
<details>
<summary>class Program - Main - DisplayGameIntro() </summary>  
<div markdown="1">

  ```c#
           //시작화면을 출력하는 메서드
            Console.Clear();

            Console.WriteLine("스파르타 마을에 오신 여러분 환영합니다.");
            Console.WriteLine("이곳에서 전전으로 들어가기 전 활동을 할 수 있습니다.");
            Console.WriteLine();
            Console.WriteLine("1. 상태보기");
            Console.WriteLine("2. 인벤토리");
            Console.WriteLine("3. 상점");
            Console.WriteLine("4. 던전");
            Console.WriteLine();
            Console.WriteLine("원하시는 행동을 입력해주세요.");

            int input = CheckValidInput(1, 4);     //1~4중에 입력받고 메서드
            switch (input)
            {
                case 1:                            //1이면
                    DisplayMyInfo();               //캐릭터 상태보기 호출
                    break;

                case 2:
                    DIsplayInventory();            //인벤토리 관리 메서드 호출
                    break;
                case 3:
                    DisplayStore();                //상점을 메서드 호출
                    break;
                case 4:
                    DisplayDungeon();              //던전 메서드 호출
                    break;


  ```
</div>
</details>  

<details>
<summary>class Program - Main - DisplayGameIntro() - DisplayMyInfo()</summary>  
<div markdown="1">

  ```c#
           static void DisplayMyInfo()  //캐릭터의 상태를 보여주는 메서드
        {
            Console.Clear();

            Console.WriteLine("상태보기");
            Console.WriteLine("캐릭터의 정보를 표시합니다.");
            Console.WriteLine();
            Console.WriteLine($"{player.Name}({player.Job})");
            Console.WriteLine($"Lv.{player.Level}");
            
                
                    
            Console.Write($"공격력 :{player.Atk}");
            AddAbility("공격력 + "); Console.Write($"  총 : {totalAtk}");   //AddAbility("공격력 + ") : 같은 이름의 능력에 아이템의 능력치를 출력해주는 메서드 
            Console.WriteLine();
            Console.Write($"방어력 : {player.Def}");
            AddAbility("방어력 + "); Console.Write($"  총 : {totalDef}");
            Console.WriteLine();


            Console.Write($"체력 : {player.Hp}");
            AddAbility("체력 + "); Console.Write($"  총 : {totoalHP}");
            Console.WriteLine();
            //player.Gold = totalGold;
            Console.WriteLine($"Gold : {player.Gold} G");
            Console.WriteLine();
            Console.WriteLine("0. 나가기");

            int input = CheckValidInput(0, 0);
            switch (input)
            {
                case 0:
                    DisplayGameIntro();
                    break;

            }
        }
  ```
<details>
<summary>class Program - Main - DisplayGameIntro() - DisplayMyInfo() - AddAbility(string AbilityName) </summary>  
<div markdown="1">

  ```c#
            static void AddAbility(string AbilityName)  //상태창에 장착한 아이템의 능력치를 추가하는 메서드
        {
            for (int i = 0; i < Item.Count; i++)
            {
                if (Item[i].IsWearing == true)  //플레이어가 장착한 옷이라면
                {
                    if (Item[i].WhatAbility == AbilityName)  //아이템의 능력이름과 입력받은 능력의 이름이 같으면 ex) 능력이름이 공격력으로 같으면
                    {                     
                        Console.Write($"(+{Item[i].AbilityNunber})"); //상태창에 아이템의 능력치 출력
                    }
                }
            }
        }
  ```
</div>
</details>                
</div>
</details>  

<details>
<summary>class Program - Main - DisplayGameIntro() - DIsplayInventory()  </summary>  
<div markdown="1">

  ```c#
            static void DIsplayInventory()  //보유중인 아이템을 관리할 수 화면을 출력하는 메서드
        
            Console.Clear();

            Console.WriteLine("인벤토리");
            Console.WriteLine("보유 중인 아이템을 관리할 수 있습니다.");
            Console.WriteLine();
            Console.WriteLine("[아이템 목록]");
            ItemListPrint();

            Console.WriteLine();
            Console.WriteLine("1. 장착관리");
            Console.WriteLine("0. 나가기");

            Console.WriteLine();
            Console.WriteLine("원하시는 행동을 입력해주세요.");

            int input = CheckValidInput(0, 1);
            switch (input)
            {
                case 0:
                    DisplayGameIntro();             //게임초기화면으로 가기
                    break;
                case 1:
                    DisplayItemManagement();        //아이템 장착관리 화면으로 가기
                    break;


            }

          
        }
  ```  

<details>
<summary>class Program - Main - DisplayGameIntro() - DIsplayInventory() - DisplayItemManagement()  </summary>  
<div markdown="1">

  ```c#
            static void DisplayItemManagement()  //아이템 장착관리 화면
        {
            Console.Clear();

            Console.WriteLine("인벤토리 - 장착 관리");
            Console.WriteLine("보유 중인 아이템을 관리할 수 있습니다.");
            Console.WriteLine();
            Console.WriteLine("[아이템 목록]");
            ItemManagementPrint();                     //아이템 관리를 출력하는 메서드

            Console.WriteLine();
            Console.WriteLine("0. 나가기");


            while (true)                      //반복문 실행
            {          
               
                if(SelectItem() == false)     //SelectItem()메서드가 fasle를 반환하면
                {
                    break;                    //반복문 탈출
                }
                Console.Clear();           
                Console.WriteLine("인벤토리 - 장착 관리");
                Console.WriteLine("보유 중인 아이템을 관리할 수 있습니다.");
                Console.WriteLine();
                Console.WriteLine("[아이템 목록]");
                ItemManagementPrint();

                Console.WriteLine();
                Console.WriteLine("0. 나가기");
            }
            DisplayGameIntro();
        }
  ```  
<details>
<summary>class Program - Main - DisplayGameIntro() - DIsplayInventory() - DisplayItemManagement() - ItemManagementPrint()</summary>  
<div markdown="1">

  ```c#
            static void ItemManagementPrint()  //창착관리 출력 메서드 -> ItemListPrint()에 번호만 붙임
        {
            for (int i = 0; i < Item.Count; i++)  //리스트 반복분
            {

                if (Item[i].IsWearing == true)    //아이템이 장착되어 있다면
                {
                    Console.WriteLine($"- {i + 1} [E]{Item[i].ItemName}    |  {Item[i].WhatAbility}{Item[i].AbilityNunber} | {Item[i].Explanation}"); //[E]를 붙어서 출력                 
                }
                else //장착하지 않았다면
                {
                    Console.WriteLine($"-{i + 1} {Item[i].ItemName}    |  {Item[i].WhatAbility}{Item[i].AbilityNunber} | {Item[i].Explanation}");  //[E]빼고 출력              
                }
            }
        }
  ```
</div>
</details>  

<details>
<summary>class Program - Main - DisplayGameIntro() - DIsplayInventory() - DisplayItemManagement() - SelectItem()</summary>  
<div markdown="1">

  ```c#
            static bool SelectItem()  //장착선택 메서드
        {

            
            int i = Convert.ToInt32(Console.ReadLine());  //입력받기
            Console.WriteLine("i :" + i);
            if (i-1>=0 && i-1 < Item.Count)  //입력받은 수-1이 아이템인덱스에 있다면
            {
                if (Item[i-1].IsWearing == true)  //이미 장착중이라면
                {                          
                    Item[i - 1].IsWearing = false; //장착 해제
                    totalAtk = TotalAbility("공격력 + ", player.Atk);
                    totalDef = TotalAbility("방어력 + ", player.Def);
                    totoalHP = TotalAbility("체력 + ", player.Hp);
                    totalGold = player.Gold;
                }
                else //장착x였다면
                {                   
                    Item[i - 1].IsWearing = true;  //장착
                    totalAtk = TotalAbility("공격력 + ", player.Atk);
                    totalDef = TotalAbility("방어력 + ", player.Def);
                    totoalHP = TotalAbility("체력 + ", player.Hp);
                    totalGold = player.Gold;
                }
                return true;
            }
            else if (i == 0)  //0이면
            {
                
                return false;  //false반환 -> while문을 빠져나가기 위한 것
            }
            else
            {
                Console.WriteLine("잘못된 입력입니다.");
                return true;
            }
           
        }
  ```    
<details>
<summary>class Program - Main - DisplayGameIntro() - DIsplayInventory() - DisplayItemManagement() - SelectItem() - TotalAbility(string ItemAbilityName, int PlayerAbiliy)</summary>  
<div markdown="1">

  ```c#
            sstatic int TotalAbility(string ItemAbilityName, int PlayerAbiliy)  //플레이어의 능력과 아이템능력이 같으면 능력치를 더해서 총합을 반환하는 메서드
        {
            int totalAbility = 0;
            for (int i = 0; i < Item.Count; i++)
            {
                if (Item[i].IsWearing == true)  //장착한 옷이라면
                {
                    if (Item[i].WhatAbility == ItemAbilityName)  //아이템의 능력과 입력받은 능력의 이름이 같으면
                    {                   
                        totalAbility += Item[i].AbilityNunber;   //totalAbility에 아이템능력치 더하기
                    }
                }
            }
            totalAbility = totalAbility + PlayerAbiliy;         //totalAbility 플레이어의 능력치도 더하기
            return totalAbility; //totalAbility반환
        }
  ```  

</div>
</details>    

</div>
</details>    
</div>
</details>   
</div>
</details>  

<details>
<summary>class Program - Main - DisplayGameIntro() -  DisplayStore()</summary>  
<div markdown="1">

  ```c#
            static void DisplayStore()    //상점화면을 표시하는 메서드
        {
            Console.Clear();
            Console.WriteLine("상점");
            Console.WriteLine("필요한 아이템을 얻을 수 있는 상점입니다.");
            Console.WriteLine("");

            Console.WriteLine("[보유 골드]");
            Console.WriteLine($"{player.Gold} G");
            Console.WriteLine("");

            Console.WriteLine("[아이템 목록]");
            for (int i = 0; i < StoreItem.Count; i++)
            {
                Console.WriteLine($"-{StoreItem[i].ItemName}    |  {StoreItem[i].WhatAbility}{StoreItem[i].AbilityNunber} | {StoreItem[i].Explanation}   |  {StoreItem[i].Gold}G");
            }
            Console.WriteLine("");
            Console.WriteLine("1. 아이템 구매");
            Console.WriteLine("0. 나가기");

            int input = CheckValidInput(0, 1);
            switch (input)
            {
                case 0:
                    DisplayGameIntro();  
                    break;

                case 1:
                    DIsplayStoreSsll();  //상점에서 아이템을 사고파는 화면을 출력하는 메서드
                    break;
            }

        }
  ```    
<details>
<summary>class Program - Main - DisplayGameIntro() -  DisplayStore() -DIsplayStoreSsll()</summary>  
<div markdown="1">

  ```c#
            static void DIsplayStoreSsll()  //상점구매화면을 출력하는 메서드
        {
            Console.Clear();
            Console.WriteLine("상점 - 아이템 구매");
            Console.WriteLine("필요한 아이템을 얻을 수 있는 상점입니다.");
            Console.WriteLine("");

            Console.WriteLine("[보유 골드]");
            Console.WriteLine($"{player.Gold} G");
            Console.WriteLine("");

            Console.WriteLine("[아이템 목록]");
            StoreItemListPrint();                //StoreItemListPrint() 상점에 있는 아이템을 출력하는 메서드
            Console.WriteLine("");
          
            Console.WriteLine("0. 나가기");
            while (true)                         //반복문
            {
                if(SelectSell() == false)        //SelectSell()메서드가 false를 반환하면
                {
                    break;                       //반복문 탈출
                }
                Console.Clear();
                Console.WriteLine("상점 - 아이템 구매");
                Console.WriteLine("필요한 아이템을 얻을 수 있는 상점입니다.");
                Console.WriteLine("");

                Console.WriteLine("[보유 골드]");
                Console.WriteLine($"{player.Gold} G");
                Console.WriteLine("");

                Console.WriteLine("[아이템 목록]");
                StoreItemListPrint();
                Console.WriteLine("");

                Console.WriteLine("0. 나가기");
            }
            DisplayMyInfo();
        }
  ```    

<details>
<summary>class Program - Main - DisplayGameIntro() -  DisplayStore() -DIsplayStoreSsll() - StoreItemListPrint()</summary>  
<div markdown="1">

  ```c#
            static void StoreItemListPrint()     //상점구매리스트출력 메서드
        {
            for (int i = 0; i < StoreItem.Count; i++)   //상점리스트만큼 증가
            {
                if (StoreItem[i].IsSell == true)  // 상점이 플레이어에게 물건을 팔았다면
                {
                    Console.WriteLine($"-{i + 1} {StoreItem[i].ItemName}    |  {StoreItem[i].WhatAbility}{StoreItem[i].AbilityNunber} | {StoreItem[i].Explanation}   |  구매완료");  //구매완료 출력
                }
                else
                {
                    Console.WriteLine($"-{i + 1} {StoreItem[i].ItemName}    |  {StoreItem[i].WhatAbility}{StoreItem[i].AbilityNunber} | {StoreItem[i].Explanation}   |  {StoreItem[i].Gold}G");  //아이템의 가격 출력
                }
            }
        }
  ```  

</div>
</details>   
<details>
<summary>class Program - Main - DisplayGameIntro() -  DisplayStore() -DIsplayStoreSsll() - SelectSell()</summary>  
<div markdown="1">

  ```c#
            static bool SelectSell()  //어떤걸 사고 팔지 선택하는 메서드
        {
            int i = Convert.ToInt32(Console.ReadLine());  //사고 팔 아이템번호 입력받기        
            if (i - 1 >= 0 && i - 1 < StoreItem.Count)    //입력받은 번호가 아이템리스트 인덱스안에 있다면
            {
                if (StoreItem[i - 1].IsSell == true)      //이미 플레이어가 가지고 있다면
                {
                    StoreItem[i - 1].IsSell = false;       //상점에 팔기
                    player.Gold += (int)(StoreItem[i - 1].Gold * 0.85);  //돈 받기
                    Item.Remove(StoreItem[i - 1]);         //플레이어가 가지고있는 아이템리스트에서 제거
                    Console.WriteLine($"{player.Gold}G");
                    Console.WriteLine("판매 완료!");
                    Thread.Sleep(1000);
                } 
                else  //플레이어가 물건을 살 때
                {              
                  
                    if (player.Gold >= StoreItem[i - 1].Gold)   //플레이어의 돈이 살 물건의 돈보다 같거나 많다면
                    {
                        StoreItem[i - 1].IsSell = true;         //물건사기
                        player.Gold -= StoreItem[i - 1].Gold;   //플레이어의 돈에서 물건 가격빼기
                        Console.WriteLine($"{player.Gold}G");
                        Item.Add(StoreItem[i - 1]);             //플레이어 아이템리스트에 추가
                        Console.WriteLine("구매 완료!");
                        Thread.Sleep(1000);
                    }
                    else
                    {
                        Console.WriteLine("금액이 부족합니다.");  
                        Thread.Sleep(1000);
                    }
                }
                return true;
            }
            else if (i == 0)                                     //0을 누르면
            {

                return false;                                    //false 반환 -> while문을 빠져나가기 위해서
            }
            else
            {
                Console.WriteLine("잘못된 입력입니다.");
                return true;
            }
        }
  ```  

</div>
</details>    
   

</div>
</details>    

</div>
</details>  

<details>
<summary>class Program - Main - DisplayGameIntro() -  DisplayDungeon()</summary>  
<div markdown="1">

  ```c#
            static void DisplayDungeon()  //던전화면을 출력하는 메서드
        {
            Console.Clear();
            Console.WriteLine("던전입장");
            Console.WriteLine("이곳에서 던전으로 들어가기전 활동을 할 수 있습니다.");
            Console.WriteLine("");

            Console.WriteLine("1. 쉬운 던전     | 방어력 5 이상 권장");
            Console.WriteLine("2. 일반 던전     | 방어력 11 이상 권장");
            Console.WriteLine("3. 어려운 던전    | 방어력 17 이상 권장");
            Console.WriteLine("4. ? 던전    | 방어력 999 이상 권장");
            Console.WriteLine("0. 나가기");

            int input = CheckValidInput(0, 4);
            switch (input)
            {
                case 0:
                    DisplayGameIntro();
                    break;

                case 1:
                    DungeonLevel(4,1000);               //던전권장 방어력과 얻는보상을 설정하는 메서드  
                    DisplayDungeonResult("쉬운",isWin); //
                    break;

                case 2:
                    DungeonLevel(11,1700);
                    DisplayDungeonResult("일빈",isWin);
                    break;

                case 3:
                    DungeonLevel(17,2500);
                    DisplayDungeonResult("어려움", isWin);
                    break;

                case 4:
                    DungeonLevel(999,9999);
                    DisplayDungeonResult("??", isWin);
                    break;

            }

        }
  ```   
<details>
<summary>class Program - Main - DisplayGameIntro() -  DisplayDungeon()</summary>  
<div markdown="1">

  ```c#
            static void DisplayDungeon()  //던전화면을 출력하는 메서드
        {
            Console.Clear();
            Console.WriteLine("던전입장");
            Console.WriteLine("이곳에서 던전으로 들어가기전 활동을 할 수 있습니다.");
            Console.WriteLine("");

            Console.WriteLine("1. 쉬운 던전     | 방어력 5 이상 권장");
            Console.WriteLine("2. 일반 던전     | 방어력 11 이상 권장");
            Console.WriteLine("3. 어려운 던전    | 방어력 17 이상 권장");
            Console.WriteLine("4. ? 던전    | 방어력 999 이상 권장");
            Console.WriteLine("0. 나가기");

            int input = CheckValidInput(0, 4);
            switch (input)
            {
                case 0:
                    DisplayGameIntro();
                    break;

                case 1:
                    DungeonLevel(4,1000);               //던전권장 방어력과 얻는보상을 설정하는 메서드  
                    DisplayDungeonResult("쉬운",isWin); //
                    break;

                case 2:
                    DungeonLevel(11,1700);
                    DisplayDungeonResult("일빈",isWin);
                    break;

                case 3:
                    DungeonLevel(17,2500);
                    DisplayDungeonResult("어려움", isWin);
                    break;

                case 4:
                    DungeonLevel(999,9999);
                    DisplayDungeonResult("??", isWin);
                    break;

            }

        }
  ```  

</div>
</details>         

</div>
</details>        
  

                 

