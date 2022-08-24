# 구구단 구현

```
import java.util.Scanner;

class gugudan {
    public gugudan(int value) {
        if (value < 2 || value >9){
            System.out.println("2와 9사이의 값을 넣어주세요.");
        }
        else {
            int i =1;
            while (i<=9){
                int result = value*i;
                System.out.println(result);
                i++;
        }
        }
    }
}

public class multiplicationTable {
    public static void main(String[] args) {
        System.out.println("구구단 중 출력할 단은?");

        Scanner scanner = new Scanner(System.in);
        int value = Integer.parseInt(scanner.nextLine());

        System.out.println(value+"table");
        new gugudan(value);
    }
}
```

> 구구단의 몇단을 넣을지 값을 scannner 함수를 통해 넣는다.
> 이때 넣는 값이 숫자가 되기 위해 int value = Integer.parseInt(scanner.nextLine()); 을 적> 용한다. 
> 구구단을 계산하는 class를 따로 만들어서 main함수를 조금 더 효율적으로 만든다. 


#  구구단 구현 (배열을 활용)

```
import java.util.Scanner;

public class multiplicationTable {
    public static void main(String[] args) {
        int[] result = new int[9]; //배열의 크기를 9로 설정
        Scanner scanner = new Scanner(System.in);
        int num = Integer.parseInt(scanner.nextLine());

        for(int i=0; i< result.length; i++){
            result[i] = num*(i+1);
        }
        for(int i=0;i< result.length; i++){
            System.out.println(result[i]);
        }
    }
}
```

*배열에 구구단 값을 넣음으로써 공간에 데이터값을 저장하는 법을 익힘

## 배열을 이용하여 구구단 만드는 다른방법

```
import java.util.Scanner;

public class multiplicationTable {
    public static int[] calculate(int times){
        int[] result = new int[9]; //크기가 9인 새로운 배열 result 생성
        for(int i=0; i<result.length; i++){
            result[i] = times * (i+1);
        }
        return result;
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int times = Integer.parseInt(scanner.nextLine());
        int[] result = calculate(times);
        for(int i=0;i<result.length;i++){
            System.out.println(result[i]);
        }
    }
}
```

# 구구단 구현(method 사용)

*2개의 method - calculate, print 를 사용하여 보다 간단한 코딩으로 변환

```
public class gugudan {
    public static int[] calculate(int times){ //int[] -> 출력이 되는 형식
        int[] result = new int[9];
        for(int i=0; i < result.length; i++) {
            result[i] = times * (i + 1);
        }
        return result; //int[] 타입인 result를 return 한다.
    }

    public static void print(int[] result){ //입력값만 있지 출력(return 값이 없다)->void
        for(int i=1; i<result.length;i++){
            System.out.println(result[i]);
        }
    }


    public static void main(String[] args) {

        for(int i=2; i<10; i++) {
            int[] result = calculate(i);

            print(result);
        }
    }
}

```
# 구구단 (입력한 두 숫자에 따른 구구단)

>","로 구분하는 두 숫자를 문자열로 받고 이를 다시 각각의 숫자(int)값으로 변환하여 계산.

```
import java.util.Scanner;

public class GugudanFinal {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String num = scanner.nextLine(); //문자열로 받는 이유. 아래에 쓰이는 ","때문에

        String[] splitedNum = num.split(","); //","을 기준으로 숫자를 나눈다.

        int first = Integer.parseInt(splitedNum[0]); // 각 문자를 int 값으로 변환.
        int second = Integer.parseInt(splitedNum[1]);

        for(int i=2; i<= first; i++){
            for(int j=1; j<=second; j++){
                System.out.println(i+"*"+j+"="+(i*j) );
            }
        }
    }
}
```