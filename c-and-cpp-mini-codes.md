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
