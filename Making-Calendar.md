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