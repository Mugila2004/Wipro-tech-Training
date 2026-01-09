# Wipro-tech-Training
Harshad number
import java.io.*;
import java.util.*;

public class Solution {

    public static void main(String[] args) {
        Scanner sc=new Scanner(System.in);
        int n=sc.nextInt();
        int sum=0;
        int temp=n;
        while(n>0){
            int a=n%10;
            sum+=a;
            n/=10;
        }
        if(temp%sum==0){
            System.out.println("Harshad Number");
        }else{
           System.out.println("Not Harshad Number") ;
        }
    }
}
