* int/double to string

        std::to_string(3.1415926);

* trim string in cpp

        // trim trailing spaces
        size_t endpos = str.find_last_not_of(" \t");
        if( string::npos != endpos )
            str = str.substr( 0, endpos+1 );
        // trim leading spaces
        size_t startpos = str.find_first_not_of(" \t");
        if( string::npos != startpos ) 
            str = str.substr( startpos );

* set::lower_bound(x)  
    http://stackoverflow.com/questions/11229934/why-is-stdsetlower-boundx-effectively-defined-as-the-smallest-number  
    http://www.cplusplus.com/reference/set/set/lower_bound/

   
* vector.resize(n,n)  
    http://www.cplusplus.com/reference/vector/vector/resize/


links refferred to while coding generic writer with for_each and template function
http://stackoverflow.com/questions/7397768/choice-between-vectorresize-and-vectorreserve  
http://stackoverflow.com/questions/12001410/what-is-the-reason-behind-cbegin-cend  
http://stackoverflow.com/questions/12490508/c-get-vector-type  
http://en.cppreference.com/w/cpp/language/function_template  
 
priority queue good explanation on ordering
http://stackoverflow.com/questions/10765586/priority-queue-of-pairs-in-reverse-order

Check and burn
http://en.cppreference.com/w/cpp/algorithm/  
http://en.cppreference.com/w/cpp/utility/functional/  


sprial matrix filling

    int[][] spiralNumbers(int n) {
    int[][] re = new int[n][n];
    int l = 0, t = 0, r = n - 1, d = n - 1, c = 1;
    while (l <= r) {
        for (int i = l; i <= r; i++) re[t][i] = c++;
        t++;
        for (int i = t; i <= d; i++) re[i][r] = c++;
        r--;
        for (int i = r; i >= l; i--) re[d][i] = c++;
        d--;
        for (int i = d; i >= t; i--) re[i][l] = c++;
        l++;
    }
    return re;
    }

