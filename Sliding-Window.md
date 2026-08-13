# Sliding Window Patterns in C++

## 1. Constant Window
**Scenario:** You need to find the maximum/minimum sum (or average) of exactly K consecutive elements.
**Method:** Calculate the result for the first window of size K. Then, slide the window across the array one element at a time—subtracting the element that falls out of the left side and adding the new element that enters the right side.

```cpp
int maxSum(vector<int>& arr, int k) {
    int max_sum = 0, current_sum = 0;
    
    // 1. Find the sum of the first window
    for (int i = 0; i < k; i++) {
        current_sum += arr[i];
    }
    max_sum = current_sum;

    // 2. Slide the window
    int L = 0, R = k - 1;
    while (R < arr.size() - 1) {
        current_sum -= arr[L]; // Remove the element leaving the window
        L++;
        R++;
        current_sum += arr[R]; // Add the new element entering the window
        max_sum = max(max_sum, current_sum);
    }
    
    return max_sum;
}

```

## 2. Longest Subarray / Substring

**Scenario:** Find the maximum length of a subarray that meets a specific condition (e.g., sum <= K).
**Method:** The optimal O(N) approach. Instead of shrinking the window back to a valid state using a while loop, change it to an if condition. If the window becomes invalid, just shift the entire window forward (L++) once. This keeps the window size locked at the maximum length found so far.

```cpp
int longestSubarray(vector<int>& arr, int k) {
    int L = 0, R = 0, max_len = 0, sum = 0;
    
    while (R < arr.size()) {
        sum += arr[R]; // Expand the window
        
        // If invalid, shift the window forward without shrinking its length
        if (sum > k) { 
            sum -= arr[L];
            L++;
        }
        
        // If valid, update the maximum length
        if (sum <= k) {
            max_len = max(max_len, R - L + 1);
        }
        R++;
    }
    return max_len;
}

```

## 3. Number of Subarrays with an Exact Condition

**Scenario:** Find the exact count of subarrays where the condition is strictly equal (e.g., sum == K).
**Method:** Break it into two simpler "Pattern 2" problems: `Count(sum == K) = Count(sum <= K) - Count(sum <= K - 1)`

```cpp
// Helper function using Pattern 2 logic to count windows <= target
int countAtMost(vector<int>& arr, int k) {
    if (k < 0) return 0;
    int L = 0, R = 0, count = 0, sum = 0;
    
    while (R < arr.size()) {
        sum += arr[R];
        
        // Must use the while loop here to count ALL valid sub-segments
        while (sum > k && L <= R) {
            sum -= arr[L];
            L++;
        }
        
        count += (R - L + 1); // Add the number of valid subarrays ending at R
        R++;
    }
    return count;
}

// Main execution:
int countExactSubarrays(vector<int>& arr, int k) {
    return countAtMost(arr, k) - countAtMost(arr, k - 1);
}

```

## 4. Shortest / Minimum Window

**Scenario:** Find the minimum length of a subarray meeting a condition (e.g., sum >= K).
**Method:** Expand R until you get a valid window. Once it is valid, immediately try to shrink it from the left using a while loop to find the smallest possible valid window. Update the minimum length during the shrinking phase.

```cpp
int shortestWindow(vector<int>& arr, int k) {
    int L = 0, R = 0, min_len = INT_MAX, sum = 0;
    
    while (R < arr.size()) {
        sum += arr[R]; // Expand the window
        
        // Once the window is valid, update the min length and shrink
        while (sum >= k && L <= R) { 
            min_len = min(min_len, R - L + 1);
            sum -= arr[L]; // Shrink from the left
            L++;
        }
        R++;
    }
    
    return min_len == INT_MAX ? 0 : min_len;
}

```

