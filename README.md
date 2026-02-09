# Loops
Just started the loop concept in python
# For Loops
#{For Lists}
list_1=[10,20,30,40,50,60,70,80,90,100]
for i in range(1,11):
    print(i)

#{For Tuples}
tuple_1=(10,20,30,40,50,60,70,80,90,100)
for i in tuple_1:
    print(i)

#{For Set}
set_1={10,20,30,40,50}
for i in set_1:
    print(i)

#{For dict}
dict_1={"Name":"Aditya","Age":22,"Course":"Aiml"}
for i in dict_1:
    print(i)
for j in dict_1.values():
    print(j)
for k in dict_1.items():
    print(k) 

    #Built-in Functions
    #1.range
    #2.enumerate
    #3.zip

 #1.Range
for i in range(1,11):
    print(i)   

  #2.enumerate 
list=[10,20,30,40,50]
for i in enumerate(list):
    print(i) 

  #3.zip {For 2 or more list/tuples}
list_1=[10,20,30,40,50]
list_2=[12,32,45,77,89] 
for i,j in zip(list_1,list_2):
    print(i+j)
