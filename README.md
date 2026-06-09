# java-palindrome checker 
Checking wheter the given word is palindrome or not.

package com.Student;
import java.util.Scanner;

public class Student {
    public static void main (String[] args) {
      Scanner sc = new Scanner (System.in);
        System.out.print("Enter the word :");

        String word = sc.next();

        Boolean palindrome = true;

        for(int i =0 ; i< word.length()/2 ; i++ ){
            if (word.charAt(i) != word.charAt (word.length()-1-i)) {
                palindrome = false;
                break;

            }
        }

        if (palindrome){
            System.out.println("Yes its  a palindrome ");
        }else{
            System.out.println("Not a palindrome ");
        }
      }

 }


//AUTHOR
SACHIT JHA 
