time difference in seconds

    import datetime as dt
    start="09:35:23"
    end="10:23:00"
    start_dt = dt.datetime.strptime(start, '%H:%M:%S')
    end_dt = dt.datetime.strptime(end, '%H:%M:%S')
    diff = (end_dt - start_dt) 
    diff.seconds/60 

save and load list/dict to file

    import pickle

    mydict = {'a': 1, 'b': 2, 'c': 3}
    output = open('myfile.pkl', 'wb')
    pickle.dump(mydict, output)
    output.close()

    pkl_file = open('myfile.pkl', 'rb')
    mydict2 = pickle.load(pkl_file)
    pkl_file.close()

