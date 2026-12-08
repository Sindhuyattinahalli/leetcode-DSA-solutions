# leetcode-DSA-solutions

---
# Arrays - Easy
## [1480 - RunningSum.java](https://leetcode.com/problems/running-sum-of-1d-array/)
``` DSA
class Solution {
    public int[] runningSum(int[] nums) {
        int b[] = new int[nums.length];
        int sum = 0;
        for(int i=0;i<nums.length;i++){
            sum = sum + nums[i];
             b[i] = sum ;
        }
        return b ;   
    }
}
```
---

## [Second Largest](https://www.geeksforgeeks.org/problems/second-largest3735/)
```DSA
class Solution {
    public int getSecondLargest(int[] arr) {
        int largest = Integer.MIN_VALUE;
        int SLargest = Integer.MIN_VALUE;
        for(int i=0; i<arr.length;i++){
            if(arr[i] > largest){
                SLargest = largest;
                largest = arr[i]; 
            }
            else if(arr[i] > SLargest && arr[i] != largest){
                SLargest = arr[i];
                } 
        }
        return (SLargest == Integer.MIN_VALUE) ? -1 : SLargest;
    }
    }
```
## [1-Two Sum](https://leetcode.com/problems/two-sum/)
``` DSA
class Solution {
    public int[] twoSum(int[] nums, int target) {
        int sum;
        for(int i =0; i<nums.length;i++){
          for(int j = i+1; j<nums.length;j++){
            sum = nums[i]+nums[j];
            if(sum == target){
                return new int[]{i,j};
                
            
    }
}
        }
        return new int[]{};
    }
    
}
        
```
## [35-Search Insert Position](https://leetcode.com/problems/search-insert-position/)
```DSA
class Solution {
    public int searchInsert(int[] nums, int target) {
        for(int i=0;i<nums.length;i++){
            if(nums[i] >= target){
                return i;
            }
        }
        return nums.length;

    }
}
```
## [283 - Move Zeroes](https://leetcode.com/problems/move-zeroes/description/)
```DSA
class Solution {
    public void moveZeroes(int[] nums) {
        int j =0;
        for(int i=0;i<nums.length;i++){
            if(nums[i]!=0){
                int temp = nums[i];
                nums[i] = nums[j];
                nums[j] = temp;
                j++;
            }
        }
    }
}
```
## [2529 - Maximum Count Of Positive Integer and Negative Integer](https://leetcode.com/problems/maximum-count-of-positive-integer-and-negative-integer/description/)
```DSA
class Solution {
    public int maximumCount(int[] nums) {
        int positive = 0;
        int negative = 0;
        for(int i=0; i<nums.length;i++){
            if(nums[i]>0){
                positive++;
            }
            if(nums[i]<0){
                negative++;
            }
        }
            int max_count = Math.max(positive,negative);

            return max_count;
        }
     
    }
```
## [905 -Sort Array By Parity](https://leetcode.com/problems/sort-array-by-parity/)
```DSA
class Solution {
    public int[] sortArrayByParity(int[] nums) {
        int [] b = new int[nums.length];
        int j =0;
        for(int i =0; i<nums.length;i++){
                if(nums[i]%2==0){
                    int temp = nums[i];
                    nums[i] = nums[j];
                    nums[j] = temp;
                    j++;
                }
                
            }
            return nums;
        
        
    }
}
```
## [1051-Hight Checker](https://leetcode.com/problems/height-checker/)
```DSA
class Solution {
    public int heightChecker(int[] heights) {
        int arr[] = heights.clone();
        int count = 0;
        for(int i=0; i<heights.length-1;i++){
            int mini = i;
            for( int j=i;j<heights.length;j++){
                if(heights[j] < heights[mini]){
                    mini = j;
                }
            }

            int temp = heights[i];
            heights[i] = heights[mini];
            heights[mini] = temp;

        }
        for(int i=0; i<heights.length;i++){
        if(arr[i] != heights[i]){
            count++;
        }
        }

    return count;
        
    }
}
```
## [1365 -How-Many-Numbers-Are-Smaller-Than-The-Current-Number](https://leetcode.com/problems/how-many-numbers-are-smaller-than-the-current-number/)
```DSA
class Solution {
    public int[] smallerNumbersThanCurrent(int[] nums) {
        int b[] = new int[nums.length];
        for(int i=0;i<nums.length;i++){
        int count =0;
        for(int j=0;j<nums.length;j++){
            if(nums[j]<nums[i]){
                count++;
            }
        }
        b[i] = count;
        
    }
    return b;
}
}
```
## [1752 - Check if Array is Sorted and Rotated](https://leetcode.com/problems/check-if-array-is-sorted-and-rotated/)
```DSA
class Solution {
    public boolean check(int[] nums) {
        int count = 0;

        for (int i = 0; i < nums.length - 1; i++) {
            if (nums[i] > nums[i + 1]) {
                count++;
            }
        }

        if (nums[nums.length - 1] > nums[0]) {
            count++;
        }

        if (count <= 1)
            return true;
        else
            return false;
    }
}
```
## [26-Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)
```DSA
class Solution {
    public int removeDuplicates(int[] nums) {

        if (nums.length == 0) {
            return 0;
        }

        int k = 1;

        for (int i = 1; i < nums.length; i++) {

            if (nums[i] != nums[k - 1]) {
                nums[k] = nums[i];
                k++;
            }

        }

        return k;
    }
}
```
## [217 Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)
```DSA
class Solution {
    public boolean containsDuplicate(int[] nums) {
        Arrays.sort(nums);
        for(int i =0;i<nums.length-1;i++){
            if(nums[i] == nums[i+1]){
                return true;
            }
        }
        return false;
        
    }
}
```
## [121 Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)
```DSA
class Solution {
    public int maxProfit(int[] prices) {
        int minprice = Integer.MAX_VALUE;
        int maxprice = 0;
        for(int price:prices){
            if(minprice > price){
                minprice = price;
            }
            else{
                int profit = price - minprice;
                maxprice = Math.max(maxprice,profit);
            }
        }

        return maxprice;
    }
}
```

##  [1295-Find Numbers with Even Number of Digits](https://leetcode.com/problems/find-numbers-with-even-number-of-digits/)
```DSA
class Solution {
    public int findNumbers(int[] nums) {
        int res = 0;

        for (int i = 0; i < nums.length; i++) {
            int count = 0;
            while (nums[i] > 0) {
                int rem = nums[i] % 10;
                count++;

                nums[i] = nums[i] / 10;

            }

            if (count % 2 == 0) {
                res++;
            }

        }

        return res;

    }
}
```

##  [1920 - Build Array from Permutation](https://leetcode.com/problems/build-array-from-permutation/)
```DSA
class Solution {
    public int[] buildArray(int[] nums) 
    {
        int a[] = new int[nums.length];
        for(int i = 0; i < nums.length; i++)
        {
            a[i] = nums[nums[i]];
        }

        return a;
        
    }
}
```

## [1480 - Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/)
```DSA
class Solution {
    public int[] runningSum(int[] nums) 
    {
        int res[] = new int[nums.length];
        res[0] = nums[0];
        for(int i = 1; i < nums.length; i++)
        {
            res[i] = nums[i] + res[i-1];
        }

        return res;
        
    }

}
```

## [1929 - Concatenation of Array](https://leetcode.com/problems/concatenation-of-array/)
```DSA
class Solution {
    public int[] getConcatenation(int[] nums) 
    {
        int res[] = new int[nums.length * 2];


        for(int i = 0; i < nums.length; i++)
        {
            res[i] = nums[i] ;
            res[nums.length+i] = nums[i];        
        }

        return res;
        
    }
}
```

## [1431- Kids With the Greatest Number of Candies](https://leetcode.com/problems/kids-with-the-greatest-number-of-candies/)
```DSA
class Solution {
    public List<Boolean> kidsWithCandies(int[] candies, int extraCandies) 
    {
        List<Boolean> res = new ArrayList<>();
        
        int max = candies[0];
        for(int j : candies)
        {
            if(j > max)
            {
                max = j;
            }
        }

        for(int i = 0; i < candies.length; i++)
        {
            int total_candies = candies[i] + extraCandies;
            if(total_candies >= max)
            {
                
                res.add(true);


            }

            else
            {
                res.add(false);
            }
        }

        return res;
        
    }
}
```

## [1431 - Kids With the Greatest Number OF Candies](https://leetcode.com/problems/kids-with-the-greatest-number-of-candies/)
```DSA
class Solution {
    public List<Boolean> kidsWithCandies(int[] candies, int extraCandies) 
    {
        List<Boolean> res = new ArrayList<>();
        
        int max = candies[0];
        for(int j : candies)
        {
            if(j > max)
            {
                max = j;
            }
        }

        for(int i = 0; i < candies.length; i++)
        {
            int total_candies = candies[i] + extraCandies;
            if(total_candies >= max)
            {
                
                res.add(true);


            }

            else
            {
                res.add(false);
            }
        }

        return res;
        
    }
}
```

## [136-Single Number](https://leetcode.com/problems/single-number/)

```DSA
class Solution {
    public int singleNumber(int[] nums)
    {

        int xor =0;
        for(int i = 0; i < nums.length; i++)
        {
            xor = xor ^ nums[i];
        }
        return xor;
    }
}
```

## [1351 --Count Negative Numbers in a Sorted Matrix](https://leetcode.com/problems/count-negative-numbers-in-a-sorted-matrix/)
```DSA
class Solution {
    public int countNegatives(int[][] grid) 
    {
       int count = 1;
       int res = 0;
       for(int i = 0; i < grid.length; i++)
       {
        for(int j = 0; j < grid[i].length; j++)
        {
            if(grid[i][j] < 0)
            {
               res =  count++;
            }
            else
            {
                res = 0;
            }
        }
       }

       return res;
        
    }
}
```

## [709 - To Lower Case](https://leetcode.com/problems/to-lower-case/)
```DSA
class Solution {
    public String toLowerCase(String s) 
    {
        String str = "";

        for(int i = 0; i < s.length(); i++)
        {
            char ch = s.charAt(i);
            if(ch >= 'A'  && ch <= 'Z')
            {
            ch = (char)(ch+32);
            }

            str = str + ch;
        }
        


      return str;
    
        
    }
}
```











# Arrays - Medium
## [53-Maximum SubArray](https://leetcode.com/problems/maximum-subarray/)
```DSA
class Solution {               
    public int maxSubArray(int[] a) {
        int max_sum = a[0]; 
        int sum = a[0];
        for(int i=1;i<a.length;i++){
            if(sum<0){
                sum = a[i];
            }
            else{
            sum = sum+a[i];
            }
            max_sum = Math.max(max_sum,sum);
            }                                                                                                                                                         
            return max_sum;
        }
} 
```
## [75 -Sort Colors](https://leetcode.com/problems/sort-colors/)
```DSA
class Solution {
    public void sortColors(int[] nums) {
        for(int i=0;i<nums.length-1;i++){
            for(int j=0;j<nums.length-1-i;j++){
                if(nums[j] > nums[j+1]){
                    int temp = nums[j];
                    nums[j]     = nums[j+1];
                    nums[j+1]   = temp;
                }
            }
        }
    }
}
```


## [167. Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)
```
class Solution {
    public int[] twoSum(int[] nums, int target) {
        for(int i=0;i<nums.length;i++){
            for(int j = i+1;j<nums.length;j++){
                if(nums[i]+nums[j] == target){
                    return new int[]{i+1, j+1};
                }
            }
            
    }
    return new int[]{-1, -1}; 
}
}
```
## [11 Container With Most Water](https://leetcode.com/problems/container-with-most-water/)
```DSA
class Solution {
    public int maxArea(int[] height) {

        int left = 0;
        int right = height.length-1;
        int maxarea = 0 ;
        
        while(left < right){
        int width = right - left;
        int minheight = Math.min(height[left], height[right]);
        int area = width*minheight;
        maxarea = Math.max(maxarea,area);

        if(height[left]<height[right]){
            left++;
        }
        else{
            right--;
        }
        }
        return maxarea;
    }
}
        
```
        
            












