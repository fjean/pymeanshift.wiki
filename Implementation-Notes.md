The mean shift algorithm and its C++ implementation are by Chris M. Christoudias and Bogdan Georgescu. The PyMeanShift extension provides the "glue" that is necessary in order to use this C++ implementation with Numpy arrays in Python. In PyMeanShift source code, the Christoudias and Georgescu implementation of the mean shift algorithm consists of the following files:
  * ms.h
  * ms.cpp
  * msImageProcessor.cpp
  * msImageProcessor.h
  * RAList.cpp
  * RAList.h
  * rlist.cpp
  * rlist.h
  * tdef.h
  * MSReadme.txt

See the file MSReadme.txt in the PyMeanShift sources for more information. These files were obtained from the Blepo computer vision library (http://www.ces.clemson.edu/~stb/blepo/).

For details on the mean shift algorithm, see the following paper:
> D. Comanicu, P. Meer: "[Mean shift: A robust approach toward feature space analysis](http://dx.doi.org/10.1109/34.1000236)". IEEE Transactions on Pattern Analysis and Machine Intelligence, vol. 24, no. 5, May 2002.