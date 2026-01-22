import java.io.*;
import java.util.*;

public class Solution {

    public static void main(String[] args) {
        Scanner inn = new Scanner(System.in);
         float num1 = inn.nextFloat();
        int num2 = inn.nextInt();
        int num3 = inn.nextInt();
        int num4 = inn.nextInt();
         System.out.println((int)Math.floor(num1));
         System.out.println((int)Math.ceil(num1));
        System.out.println((int)Math.sqrt(num2));
        System.out.println((int)Math.pow(num3,num4));
        
    }
}
