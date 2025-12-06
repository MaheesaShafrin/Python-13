# Python-13
Write a python program to find the largest number from the list of the numbers entered through keyboard.
n=int(input("Enter the limit less than 9999999999:"))
small=9999999999
for i in range(1,n+1):
   print("Enter",i,end='')
   a=int(input("th number:"))
   if a<small:
    small=a
   print("Smallest no. is :",small)
Output
Enter the limit less than 9999999999:87878
Enter 1th number:8
Smallest no. is : 8
Enter 2th number:7
Smallest no. is : 7
Enter 3th number:8
Smallest no. is : 7
Enter 4th number:7
Smallest no. is : 7
Enter 5th number:9
Smallest no. is : 7
