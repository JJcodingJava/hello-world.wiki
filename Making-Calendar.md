# Make calendar with println

```
public class Calender {
    public static void main(String[] args) {
        System.out.println("hello calendar");
        System.out.println("sun mon tue wed thu fri sat");
        System.out.println(" 1   2   3   4   5   6   7");
        System.out.println(" 8   9   10  11  12  13  14");
        System.out.println(" 15  16  17  18  19  20  21");
        System.out.println(" 22  23  24  25  26  27  28");
        System.out.println(" 29  30  31  ");
    }
}
```

* very,VERY not effective way.

#  Print the days of the month I input

* use 'array' and 'if'
* make the code repeat 'n' times.

```
import java.util.Scanner;

public class Calender {
    public static void main(String[] args) {
        int[] daysOfMonth = new int[12];

        for(int i=0; i<12;i++){
            if (i==1){
                daysOfMonth[i]= 28;
            }
            else{
                if(i%2 ==1){
                    daysOfMonth[i] =31;
                }
                else{
                    daysOfMonth[i]=30;
                }
            }
        }
        Scanner scanner = new Scanner(System.in);
        System.out.println("how many times repeat the code?");
        int repeat = scanner.nextInt();
        int a = 0;
        while (a < repeat){
            System.out.println("enter the month");
            Scanner months = new Scanner(System.in);
            int month = Integer.parseInt(months.nextLine());
            int days = daysOfMonth[month-1];

            System.out.println("days of month "+month+" is "+days);
            a++;
        }

    }
}
```

# Show the calendar 

* 입력하는 숫자(월) 에 따라서 해당하는 캘린더의 모습을 보여준다. 
* -1 을 입력 시 프로그램을 종료한다. 
* 1~12 월 이외의 숫자를 넣을 시 재입력을 요구한다. 

```
import java.util.Scanner;

public class CalendarPrompt {
    private static int[] max_days ={31,28,31,30,31,30,31,31,30,31,30,31};
    public static int daysOfMonth(int month){
        return(max_days[month-1]);
    }

    public static void main(String[] args) {
        while(true){
            System.out.println("Enter the month");
            System.out.print("> ");
            Scanner a = new Scanner(System.in);
            int month = a.nextInt();

            if(month == -1) {
                System.out.println("bye!");
                break;
            }

            if (month<1 || month >12 ){
                System.out.println("Entered wrong month. Please enter number between 1,12");
            }
            else{
                System.out.println("sun mon tue wed thu fri sat");
                System.out.println(" 1   2   3   4   5   6   7");
                System.out.println(" 8   9   10  11  12  13  14");
                System.out.println(" 15  16  17  18  19  20  21");
                System.out.println(" 22  23  24  25  26  27  28");
                if (daysOfMonth(month)==31){
                    System.out.println(" 29  30  31 ");
                }
                else if (daysOfMonth(month)==30) {
                    System.out.println(" 29  30 ");
                }
            }
        }
    }
}
```

>위의 코딩은 날짜를 하나하나 입력을 해야하므로 그 과정을 생략하는 코드를 넣어보자.

```
import java.util.Scanner;

public class CalendarPrompt {
    private static int[] max_days ={31,28,31,30,31,30,31,31,30,31,30,31};
    public static int daysOfMonth(int month){
        return(max_days[month-1]);
    }

    public static void main(String[] args) {
        while(true){
            System.out.println("Enter the month");
            System.out.print("> ");
            Scanner a = new Scanner(System.in);
            int month = a.nextInt();

            if(month == -1) {
                System.out.println("bye!");
                break;
            }

            if (month<1 || month >12 ){
                System.out.println("Entered wrong month. Please enter number between 1,12");
            }
            else{
                int maxdays = daysOfMonth(month);
                System.out.printf("<<%9d      >>\n",month);
                System.out.println("su mo tu we th fr sa");
                for (int j=1; j <= maxdays; j++){
                    System.out.printf("%3d",j);
                    if(j%7==0){
                        System.out.println();
                    }
                }
            }
            System.out.println();
        }
    }
}
```