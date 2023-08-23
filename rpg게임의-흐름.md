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

            int input = CheckValidInput(1, 4);     //1~4중에 입력
            switch (input)
            {
                case 1:                            //1이면
                    DisplayMyInfo();               //캐릭터 상태보기 호출
                    break;

                case 2:
                    DIsplayInventory();            //인벤토리 관리 메서드 호출
                    break;
                case 3:
                    DisplayStore();
                    break;
                case 4:
                    DisplayDungeon();
                    break;


  ```
</div>
</details>        

