=======================================================================================
HPE
=======================================================================================
Interview problems
	1. Reverse linked list
	2. Remove nth element from end in a single list.
	3. Go Memory leak.
	4. Go worker pool implementation.

func Backup(ctx context.Context, vms []VM) error {
    for _, vm := range vms {
        go func(v vm) {
            snapshot, _ := v.CreateSnapshot(ctx)
            defer snapshot.Delete()
            uploadToS3(ctx, snapshot)
        }(vm)
    }
    return nil
}

=======================================================================================
NetApp
=======================================================================================
5. 
You are given an array of length n which was originally sorted in ascending order. It has now been rotated between 1 and n times.
 For example, the array nums = [1,2,3,4,5,6] might become:
[3,4,5,6,1,2] if it was rotated 4 times.
[1,2,3,4,5,6] if it was rotated 6 times.
Given the rotated sorted array nums and an integer target, return the index of target within nums, or -1 if it is not present.
You may assume all elements in the sorted rotated array nums are unique,
Input: nums = [3,4,5,6,1,2], target = 1
Output: 4
	
6. 
You are given an integer array prices where prices[i] is the price of NeetCoin on the ith day.
You may choose a single day to buy one NeetCoin and choose a different day in the future to sell it.
Return the maximum profit you can achieve. You may choose to not make any transactions, in which case the profit would be 0.
Example 1:
Input: prices = [10,1,5,6,7,1]
Output: 6


7. Input: head = [1,2,3,4,5], left = 2, right = 4 Output: [1,4,3,2,5]
	reverse a singly linked list starting from left to right.
	
8. Input = { -9, -3, 1, 5, 7} output - {81, 49, 35, 9,1} => square of array in decending format.



======================================================================================
PureStorage
======================================================================================
1. register_cb and fire_event()

2.
// Unordered set of integers in [0, N)
//
// insert(x): Insert x into set. Subsequent lookup() returns True. NO DUPLICATES.
// remove(x): Remove x from set. Subsequent lookup() returns False.
// lookup(x): Return whether x is in the set.
// clear(): Remove all items from set. Subsequent lookup(x) returns False for all x.
// iterate(f): Call the function f for each x in the set (where lookup(x) is True).
//
// insert(x) and remove(x) have no effect if x [is / is not] already in the set. (idempotent)

#define N 1000000

typedef void (*func_t)(int);  // func_t := f(int) -> void

struct Set {
    int map[N];

    // O(1)
    void insert(int x) {
        map[x] = 1;
    }

    // O(1)
    void remove(int x) {
        map[x] = 0;
    }

    //O(1)
    bool lookup(int x) {
        return map[x] == 1;
    }

//O(N)
    void clear() {
        for (int i = 0; i < N; i++) {
            map[i] = 0;
        }
    }

//O(N)
    void iterate(func_t f) {
        for (int i = 0; i < N; i++) {
            if (map[i] == 1) {
                f(i);
            }
        }
    }
};

struct Set2 {
    int list[N];
    int count = 0;
    
    //O(count)
    void insert(int x) {
        if(!lookup(x))
            list[count++] = x; 
    }
    
    //O(count)
    void remove(int x){
        for(int i=0; i<count; i++){
            if(list[i] == x){
                list[i] = list[n];
                list[n] = 0;
                count--;
            }
        }
    }
    
    //O(count)
    void lookup(int x){
        for(int i=0; i<count; i++){
            if(list[i] == x){
                return true
            }
        }
        return false
    }
    
    //O(1)
    void clear() {
        count = 0;
    }
    
    //O(count)
    void iterate(func_t f){
        for(int i=0; i<count; i++){
            f(list[i]); //O(1)
        }
    }
}
