

[169. Majority Element](https://leetcode.com/problems/majority-element/) (leetcode)

---
Given an array `nums` of size `n`, return _the majority element_.

The majority element is the element that appears more than `⌊n / 2⌋` times. You may assume that the majority element always exists in the array.

**Example 1:**

**Input:** nums = [3,2,3]
**Output:** 3

**Example 2:**

**Input:** nums = [2,2,1,1,1,2,2]
**Output:** 2

**Constraints:**

- `n == nums.length`
- `1 <= n <= 5 * 104`
- `-109 <= nums[i] <= 109`
- The input is generated such that a majority element will exist in the array.

**Follow-up:** Could you solve the problem in linear time and in `O(1)` space?

---

과반수 (50% 초과)인 원소 찾는 방법으로 O(n) time, O(1) space로 해결할 방법이다.

Boyer-Moore Majority Vote Algorithm으로 
`과반수 원소는 다른 원소하나와 계속 짝지어 제거해도 반드시 하나는 남는다` 라는게 핵심이다.

count = 0이면 현재 원소를 candidate로,
현재 원소가 candidate랑 같으면 count++, 다르면 count--

이걸 Code로 적어보면
```typescript
function findMajorityElement(nums: number[]): number {
	let candidate = undefined;
	let count = 0;
	
	for (const num of nums) {
		if (count === 0) {
			candidate = num;
			count=1;
		} else if (candidate === num) {
			count++;
		} else {
			count--;
		}
	}
	
	return candidate;
}
```

직관적으로 이 알고리즘이 이해가 되면 좋겠지만, 사실 이게 어떻게 가능한지 나의 멍청한 뇌로는 이해가 안됐다.

흠....
이걸 stack으로 생각하면 좋은데, 
stack에 남아있는 현재 element가 currCandidate인거고, 
stack의 높이가 currCount인거다. 

|               |
| ------------- |
|               |
| currCandidate |
| currCandidate |
| currCandidate |
currCount = 3

stack에서 일어나는 일을 메모리로 할당해서 시뮬레이션하지않고, 숫자 두개로 시뮬레이션 한다 생각하면 된다. 
그렇게 하면 `과반수 원소는 다른 원소하나와 계속 짝지어 제거해도 반드시 하나는 남는다` 때문에 결국 마지막에 stack에 남아있는 애가 과반수 원소이다.

