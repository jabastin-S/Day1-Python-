n=int(input("enter n : "))
k=int(input("enter k : "))
for i in range(1,k):            
    rev=int(str(n)[::-1])        
    n=n+rev                      
    if str(n)==str(n)[::-1]:       
        print([i,n])
        break
else:
    print([-1,-1])
