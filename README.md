# programs
Armstrong..!

import java.io.*;
import java.util.*;

class checkArmstrong{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter number");
        int number = sc.nextInt();
        int number3 = number;
        int number2 = number;
        int res = 0;
        int count=0;
        int lastdigit = 0;
        int lastdigit2 = 0;
        while(number2 > 0){
           lastdigit = number2%10;
           count++;
           number2 = number2/10;
        }
        System.out.println(number2);
        while(number>0){
            lastdigit2 = number %10;
            res =  (int)Math.pow(lastdigit2, count)+res;
            number= number/10;
        }
        System.out.println(" ressult = "+ res+" number "+number3);
        if(res== number3){
            System.out.println("Given number is armstrong");
            
        }else{
            System.out.println("Not armstrong");
        }
    }
    
}
