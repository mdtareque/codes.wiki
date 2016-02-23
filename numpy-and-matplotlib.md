
## Add margin to graph

    plot_margin = 1.00
    x0, x1, y0, y1 = plt.axis()
    plt.axis((x0 - plot_margin, x1 + plot_margin, y0 - plot_margin, y1 + plot_margin))

## quick plot things

    plt.legend('upper right')
    plt.axis([0, 6, 0, 20])     # set minx, maxx, miny, maxy
    w1 = np.insert(w1, 2, 1, axis=1)  # inserts 1 in 2nd position in each 1d array

## Legend 

add labels to plot item you want legend for and just call `plt.legend()` before `plt.show()`

# Numpy

    a = np.array([1,2,3])
    a = np.array([4,5,6])
    a*-1 or -a              # [-1, -2, -3]
    np.concatenate( [a,b] ) # [1,2,3,4,5,6]
    np.dot(a, b)            # dot product
    a.flatten()             # flattens nd array to 1d
    
## slicing

    >>> a = np.array([[1, 5], [2, 6], [3, 7]])
    >>> a[0:, 1:2]
    array([[5],
       [6],
       [7]])
    >>> a[0:, 1:2].flatten()
    array([5, 6, 7])

## save/restore from file
    
    np.save('trainLbl', trainLbl)
    trainLbl = np.load('trainLbl.npy')

http://stackoverflow.com/questions/4700614/how-to-put-the-legend-out-of-the-plot  
http://scipy.github.io/old-wiki/pages/Numpy_Example_List#arange.28.29
