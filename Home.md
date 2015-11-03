Welcome to the codes wiki!

# Optimization techniques

# Links to codes with tips-n-tricks 

# 
 
# Lessons learnt from dikstras code issue:  

1. Don't declare global variables  
2. Pay attention to array bounds 0..n or 1..n  
3. Use INT_MAX for infinity or accordingly  
4. `int arr[10] = {non-zero} ;` // doesn't initialize all elements to non-zero
nor does `memset`  
use loop to initialize all values to a non-zero value or `std::fill_n(arr, size, value)` in c++