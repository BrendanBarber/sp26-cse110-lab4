# Part 2

1. It will print "3"

2. It will print "150"

3. It will print "150"

4. It will return [50, 100, 150] which is a list of discounted prices due to the "discounted.push(finalPrice)" that is called every loop.

5. It will return a ReferenceError because i is inside of the for-loops scope.

6. It will return a ReferenceError because discountedPrice is inside of the for-loops scope.

7. It will print "150"

8. It will return [50, 100, 150] which is a list of discounted prices due to the "discounted.push(finalPrice)" that is called every loop.

9. It will return a ReferenceError because i is inside of the for-loops scope.

10. It will print "3" because length was defined at the top of the function as price.length and is accessible.

11. It will return [50, 100, 150] which is a list of discounted prices due to the "discounted.push(finalPrice)" that is called every loop, since you can push to constant array.

12.
    - A. `student.name`
    - B. `student['Grad Year']`
    - C. `student.greeting()`
    - D. `student['Favorite Teacher'].name`
    - E. `student.courseLoad[0]`

13. 
    - A. `'32'`     The + leads to a string concatnation with 2 becoming '2'
    - B. `1 `   The - doesn't have string behavior so '3' becomes 3
    - C. `3 `   The null becomes a 0
    - D. `'3null'`  The + leads to concat and null becomes 'null'
    - E. `4`    The true gets treated as a 1
    - F. `0`    The false becomes 0, null becomes 0
    - G. `'3undefined'` The undefined becomes 'undefined'
    - H. `NaN`  The - means it should try subtraction, but undefined is Nan so the whole thing is Nan

14. 
    - A. `true` the string '2' gets treated as a number
    - B. `false` since both are string it makes an alphabetical comparison and '2' > '1'
    - C. `true` Double equals make '2' become 2
    - D. `false` Triple equals checks type and number !== string
    - E. `false` true becomes 1 and 1 != 2
    - F. `true` Boolean(2) is true since any non-zero number is true

15. Double equals coerces types for comparison, while triple equals also checks the type with the comparison.

16. See part2-question16.js

17. [2,4,6] We pass in [1,2,3] and the doSomething function. So in modifyArray we create a newArr, then looping through the input array and add each modified number from array into newArry, we run doSomething which multiplies each number by 2 before pushing. Then we return newArr which will be [2, 4, 6].

18. See part2-question18.js

19. It will print
    - 1
    - 4
    - 3
    - 2