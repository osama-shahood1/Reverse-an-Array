# Reverse-an-Array
Write a function to reverse the elements of an array.   Input: [1, 2, 3, 4] Output: [4, 3, 2, 1]

#include <vector>
#include <algorithm>
using namespace std;
 vector<int> reverseArray(vector<int> arr) {
    int left = 0;
    int right = arr.size() - 1;
    while (left < right) {
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        left++;
        right--;
    }
    return arr;
}
