Обратно към [[Начало|Начало new]]
***
### Днес ще научим за бройните системи, как се пишат условни оператори и множествени оператори за избор.
***
* Бройни системи
***
* Условни оператори
  - Ако искаме да изпълним някакъв израз, но само ако е изпълнено някакво условие, тогава трябва да използваме условни оператори. Трябва да използваме ключови думи `if` и `else`. Тези конструкции изчисляват изръза в скобите. Резултатът от изчислението трябва да е булев `true` и `false`.

### Пример: `if-else` конструкция
_Създайте програма, която сравнява две числа._

        `static void Main(string[] args)
            {
               int first = 3;
               int second = 5;

               if (first > second)
               {
                  Console.WriteLine("{0} is bigger than {1}", first, second);
               }
               else
               {
                  Console.WriteLine("{0} is bigger than {1}", second, first);
               }
            }`

![image](https://raw.githubusercontent.com/BaiGanio/pu-intro-with-csharp/bgteam/Useful%20things/images/fistExWeek2.png)
  ### Пример: `if-else-if-else` конструкция.
 _Създайте програма, която казва коя част от седмицата е._

     `  static void Main(string[] args)
        {
            string day = "Monday";
            string begining = "Monday";
            string end = "Sunday";

            if (day == end)
            {
                Console.WriteLine("It is the last day of the week.");
            }
            else if (day == begining)
            {
                Console.WriteLine("It is the first day of the week.");
            }
            else
            {
                Console.WriteLine("It's midweek.");
            }
        }`
![image](https://raw.githubusercontent.com/BaiGanio/pu-intro-with-csharp/bgteam/Useful%20things/images/SecondExWeek2.png)

### Пример: вложена `if` конструкция.
***
* Оператор за множествен избор `Switch-case`
   - Иползва се в ситуация, в която имаме нужда от повече от едно или две условия, за да изпълним някакъв израз. За да използваме няколко разклонения в `C#`, трябва да използваме ключови думи `switch` и `case`.
* Операторът `break` е задължителен!
### Пример: `switch-case` конструкция.
  _Напишете програма, която казва каква личност сте спрямо сезона, в който сте родени._

       `class Program
         {
           static void Main(string[] args)
            {
               Console.WriteLine("Enter what season you were born.");
               string favSeason = Console.ReadLine();

               switch(favSeason)
               {
                  case "spring": Console.WriteLine("You are a very positive person. "); break;
                  case "summer": Console.WriteLine("You are a very temperamental person."); break;
                  case "autumn": Console.WriteLine("You are a generous person."); break;
                  case "winter": Console.WriteLine("You are unpredictable and difficult person."); break;
                  default: Console.WriteLine("I don't know which is that season."); break;
              }
            }
         }`
  ![image](https://raw.githubusercontent.com/BaiGanio/pu-intro-with-csharp/bgteam/Useful%20things/images/lastExampleWeek2.png)
***
* _[[Домашна работа!!!|H2BG]]_ - kраен срок: `14-Октомври-18 23:59 часа`.
   - домашното може да бъде пратено като архив или като линк към GitHub
***
### Задачите за работа в клас
***
* Може да видите условието на задачата, след като влезнете в някой от линковете долу.
***
- [[01.EvenOrOddNumber|https://github.com/BaiGanio/PU-Intro-with-CSharp/blob/bgteam/Week%202/In%20Class%20Excersisses/01.EvenOrOdd.pdf]]
- [[02.NumberComparison|https://github.com/BaiGanio/PU-Intro-with-CSharp/blob/bgteam/Week%202/In%20Class%20Excersisses/02.NumberComparison.pdf]]
- [[03.MyNumberDiapason|https://github.com/BaiGanio/PU-Intro-with-CSharp/blob/bgteam/Week%202/In%20Class%20Excersisses/03.MyNumberDiapason.pdf]]
- [[04.CompanyBusinessCard|https://github.com/BaiGanio/PU-Intro-with-CSharp/blob/bgteam/Week%202/In%20Class%20Excersisses/04.CompanyBusinessCard.pdf]]
***
