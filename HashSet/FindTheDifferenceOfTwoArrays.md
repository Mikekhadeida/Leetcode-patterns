import java.util.*;

class Solution {
    public List<List<Integer>> findDifference(int[] nums1, int[] nums2) {

        HashSet<Integer> hashSet1 = new HashSet<>();
        HashSet<Integer> hashSet2 = new HashSet<>();

        // Store unique numbers from nums1 and nums2
        for(int i = 0; i < nums1.length; i++){
            hashSet1.add(nums1[i]);
        }

        for(int i = 0; i < nums2.length; i++){
            hashSet2.add(nums2[i]);
        }

        // Store the final differences
        ArrayList<Integer> result1 = new ArrayList<>();
        ArrayList<Integer> result2 = new ArrayList<>();

        // Find numbers in nums1 that are not in nums2
        for(int number1 : hashSet1){
            if(!hashSet2.contains(number1)){
                result1.add(number1);
            }
        }

        // Find numbers in nums2 that are not in nums1
        for(int number2 : hashSet2){
            if(!hashSet1.contains(number2)){
                result2.add(number2);
            }
        }

        // Return both result lists
        return Arrays.asList(result1, result2);
    }
}


## Complexity
**Time Complexity:** O(n + m)
- n = length of nums1
- m = length of nums2
- We loop through both arrays to add numbers to the HashSets.
- We loop through both HashSets to find the differences.
- HashSet add() and contains() take O(1) time on average.
- Total time: O(n + m).

**Space Complexity:** O(n + m)
- hashSet1 stores up to n unique numbers from nums1.
- hashSet2 stores up to m unique numbers from nums2.
- result1 and result2 store the differences.
- Total extra space: O(n + m).





//-------------------------------------------------------
/*

import java.util.*;

class Solution {
    public List<List<Integer>> findDifference(int[] nums1, int[] nums2) {
    HashSet<Integer> hashSet1 = new HashSet<>(); //need HashSet to remove duplicate 
    HashSet<Integer> hashSet2 = new HashSet<>();

    //we need to create for loop to build the HashSet to  stores unique numbers like to add new unique numbers! and after hashset, you can be able to use for loop with hashset!
    for(int i =0; i<nums1.length; i++){ //create a new variable of number1 because we need a variable that represents each item one at a time; 
        hashSet1.add(nums1[i]);  // added hashSet1 to number1
    }
    /* or this as an options 
    for (int number1 : nums1) {
    hashSet1.add(number1);
    }
    */

    for(int i=0; i<nums2.length; i++){ // other options for(int number2: nums2)
        hashSet2.add(nums2[i]);
    }


   // we need ArrayList to store the actual result, because we see the method "public List<List<Integer>> findDifference(int[] nums1, int[] nums2) {"

   ArrayList<Integer> result1 = new ArrayList<>();
   ArrayList<Integer> result2 = new ArrayList<>();


// create anther for loop for contain both hashset and avoid duplicate 
        for(int number1: hashSet1){ 
            if(!hashSet2.contains(number1)){
                // wrong its not -> hashSet1.add(number1); // to add number1 from hashSet1, only if it does NOT Contains number2!!
                // hashSet1.add(result1);
                result1.add(number1);
            }
        }

        for(int number2: hashSet2){    //   avoid -> for(int number2: nums2){  because it will give result of array with no duplicate 
            if(!hashSet1.contains(number2)){
                // hashSet2.add(result2);
                result2.add(number2);
            }
        }
        // return <result1<result2<Integer>>;
        //remember you see this from method "List<List<Integer>>" 
        return Arrays.asList(result1, result2);
    }
}

/* 
for (TYPE variable : ARRAY) {
    // add variable to the set
}

You've found 4 and 6, but we need somewhere to save them.
so we need to create a arraylist 
*/

   for(int number1: hashSet1){ 
            if(!hashSet2.contains(number1)){
                // wrong its not -> hashSet1.add(number1); // to add number1 from hashSet1, only if it does NOT Contains number2!!
                // hashSet1.add(result1);
                result1.add(number1);
            }
        }

 for(int number1=0; i<nums.length; numbers++){
    if(!HashSet2.contains(numbser1)){
        result1.add(number1);
    }
 }

 */