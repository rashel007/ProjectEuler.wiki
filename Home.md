Welcome to the ProjectEuler wiki!
# Problem 1
_If we list all the natural numbers below 10 that are multiples of 3 or 5, we get 3, 5, 6 and 9. The sum of these multiples is 23.
Find the sum of all the multiples of 3 or 5 below 1000._

**Solve**

`
int resultSumMax = 1000;
        int resultSum = 0;
        int i = 1;
        
        do {
            
            if (i % 3 == 0 || i % 5 == 0) {
                resultSum = resultSum + i;
              
            }
            i++;
            
        }while (i < 10);
        
        System.out.println(resultSum);
`
