# Zahra_list_tasks
###task1
##Tuple=[4,6,3,9,12,24,24,76,63]
##for i in range(0,len(Tuple)):
##               if Tuple[i]==24:
##                   print(i)
               
###istifadeciden list almaq        
##import random
##a=[random.randint(0,100) for i in range(10)]
##print(a)
##
##ededler=[int(x) for x in input().split()]
##print(ededler)


###task2
##Tuple = (4, 6, 3, 9, 12, 24, 24, 76, 63)
##for i in range(0,len(Tuple)):
##    if Tuple[i]%3==0:
##        print(Tuple[i])

###task3
##import random
##a=int(input())
##b=int(input())
##list1=[random.randint(a,b) for i in range(5)]
##list2=[]
##for i in list1:
##    list2+=[i+5]
##print(list1)
##print(list2)


###task4
##import random
##a=int(input())
##b=int(input())
##list1=[random.randint(a,b) for i in range(5)]
##list2=[]
##for i in list1:
##    if i%2==1:
##        list2+=[i]
##print("list1",list1)
##print("list2",list2)


##a = list(map(int,input().split()))
##max1 = float ("-inf")
##max2 = float ("-inf")
##for i in a:
##         if max1<i:
##             max2=max1
##             max1=i
##         elif max2<i and i!=max1:
##             max2=i
##             
##print(max2)


###task5
##import random
##list1=[random.randint(0,10) for i in range(7)]
##cem=0
##hasil=1
##k=0
##t=0
##m=0
##n=0
##for i in range(0,len(list1)):
##    cem+=list1[i]
##    hasil=hasil*list1[i]
##for i in range(0,len(list1)):
##    if k < list1[i]:
##        k=list1[i]
##        m=i
##    elif list1[i] < k:
##        
##        
##print(list1)
##print("cem",cem)
##print("hasil", hasil)
##print("ededi orta",cem//len(list1))
##print(k,m)
##print(t,n)

###task6
##import random
##list = [random.randint(0,100) for i in range(10)]
##cem1 = 0
##say1 = 0
##cem2 = 0
##say2 = 0
##for i in list:
##    if i>=0 and i<=50 :
##        cem1+=i
##        say1+=1
##    else:
##        cem2+=i
##        say2+=1
##print(list)
##print ("[0,50] araliginda e.o=",cem1//say1)
##print ("[50,100] araliginda e.o=",cem2//say2)
##


###task8
##k=int(input("ilk nece reqem isteyirsiniz="))
##import random
##list = [random.randint(7,15) for i in range(k)]
##print(list)


###task7
##import random
##list = [random.randint(1,15) for i in range(15)]
##k=[]
##t=int(input("ilk nece ededi isteyirsiniz="))
##for i in list:
##    k+= [i**2]
##print(k[:t])

###task9
##import random
##a=int(input("araliq1="))
##b=int(input("araliq2="))
##k=int(input("nece reqem="))
##v=0
##list1=[random.randint(a,b) for i in range(k)]
##list2=[random.randint(a,b) for i in range(k)]
##print(list1)
##print(list2)
##for i in list1:
##    if i in list2:
##        v+=1
##if v>=1:
##    print("True")
##else:
##    print("False")


###task10
##import random
##a=int(input("araliq1="))
##b=int(input("araliq2="))
##k=int(input("nece reqem="))
##
##say=0
##list1=[random.randint(a,b) for i in range(k)]
##list2=[random.randint(a,b) for i in range(k)]
##print(list1)
##print(list2)
##for i in range(0 , len(list1)):
##    for k in range(0 , len(list2)):
##        if i==k and list1[i]==list2[k]:
##            say+=1
##
##print(say)


###task11
##import random
##a=int(input("araliq1="))
##b=int(input("araliq2="))
##k=int(input("nece reqem="))
##list1=[random.randint(a,b) for i in range(k)]
##list2=[]
##print(list1)
##for i in range(1,len(list1)):
##    list2+=[list1[i]]
##print(list2+[list1[0]])
##    

###task12
##yeni_list=[]
##list1=['A' , 'B' , 'C' ]
##list2=['1' , '2' , '3']
##print(list1)
##print(list2)
##for i in range(0,len(list1)):
##        yeni_list+=[list1[i],list2[i]]
##print(yeni_list)


###task13
##import random
##a=int(input("araliq1="))
##b=int(input("araliq2="))
##k=int(input("nece reqem="))
##list=[random.randint(a,b) for i in range(k)]
##cem=0
##for i in list:
##    if i%2==1:
##        cem+=i
##    else:
##        break
##print(cem)
##print(list)


###task14
##import random
##import math
##n=int(input("nece reqem="))
##list1=[random.randint(10,50) for i in range(n)]
##list2=[]
##for i in list1:
##    if math.sqrt(i)==int(math.sqrt(i)):
##        list2=list2+[i]
##print(list1)
##print(list2)
##        

###task15
##import random
##n=int(input("nece reqem="))
##list=[random.randint(100,999) for i in range(n)]
##yeni_list=[]
##for i in list:
##    if abs(i//100+i%10)%2==1 and abs(i//100-i%10)%2==1:
##        yeni_list+=[i]
##print("list=",list)
##print("yeni_list=",yeni_list)


###task16
##def sade(a):
##    say=0
##    for i in range(2,a):
##        if a%i==0:
##            say+=1
##    if say==0:
##        return True
##    else:
##        return False
##import random
##n=int(input("nece reqem="))
##list=[random.randint(100,999) for i in range(n)]
##yeni_list=[]
##for i in list:
##    if sade(i)== True:
##        yeni_list+=[i]
##print(yeni_list)
##print(list)


###task17
##import random
##list=[random.randint(-10,10) for i in range(10)]
##yeni_list=[]
##for i in list:
##    if abs(i)%2==0 and i<0:
##        yeni_list+=[i]
##print(list)
##print(yeni_list)


###task18
##list=[1, 2, 'asf' , 123 ,-7, -45,9,-7,0]
##list1=[]
##for i in list:
##    if type(i)==int:
##        if i>=0:
##            list1+=[i]
##print(list1)


###task19
##eded=int(input("ededi daxil edin="))
##list=[]
##for i in range(1,eded+1):
##    if eded%i==0:
##        list+=[i]
##print(list)


###task20-task21


###task22
import random                                     
list=[random.randint(-100,100) for i in range(8)]
list1=[]
for i in range(0,len(list)):
    if list[i]<=0:
        list1[0]==list[i]
    else:                            ?????????????????????????????
        list1+=[list[i]]
for k in list:
    if k<0:
        list1+=[k]
print(list1)
print(list)

###task22
##import random
##list = [random. randint (-100,100) for i in range (8)]
##yeni=[0,0,0,0,0,0,0,0]
##k=len(yeni)-1
##t=0
##for i in range (0, len(list)):
##    if list[i]>0:
##        yeni[t]=list[i]
##        t+=1
##    else:
##        yeni[k]=list[i]
##        k=k-1
##print(list)
##print(yeni)


###task24
##a = list(map(int, input().split()))
##yeni=[]
##k=0
##for i in a:
##    if int(i)>k:
##        k=int(i)
##for i in a:
##    if i!=k:
##        yeni+=[i]
##print(max(yeni))


###task27
##list=[2, 3, 17, 41, 5, 76, 217, 8]
##A=[]
##B=[]
##k=len(list)//2
##t=k-1
##for i in range(0,k):
##    A=list[t::-1]
##for i in range(k,len(list)):
##    B=list[len(list):t:-1]
##print(A+B)

###task28 ???
##article_list = ["the", "a", "one", "some", "any"]
##noun_list = ["boy", "girl", "dog", "town", "car"]
##verb_list = ["drove", "jumped", "ran", "walked"
##"skipped"]
##preposition_list = ["to", "from", "over", "under", "on"]
##for i in article_list:
##    for k in noun_list:
##        for n in verb_list:
##            for p in preposition_list:
##print([i]+[k]+[n]+[p]+[i]+[k])



        


    




        
        
        































