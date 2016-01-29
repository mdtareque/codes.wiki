
## Add margin to graph

  plot_margin = 1.00
  x0, x1, y0, y1 = plt.axis()
  plt.axis((x0 - plot_margin, x1 + plot_margin, y0 - plot_margin, y1 + plot_margin))

## quick plot things
  plot.legend('upper right')
  
# Numpy

a = np.array([1,2,3])
a = np.array([4,5,6])
a*-1 or -a              # [-1, -2, -3]
np.concatenate( [a,b] ) # [1,2,3,4,5,6]
np.dot(a, b)            # dot product
