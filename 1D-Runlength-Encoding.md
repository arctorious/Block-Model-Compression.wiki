### What is Runlength Encoding

1D Run-Length Encoding (RLE) is a simple and efficient data compression method used to represent a sequence of data where consecutive identical elements are replaced with a single element followed by a count of how many times that element repeats in the sequence. It is most effective when applied to data with extended sequences of repeated values. In cases where the input data contains many unique values or frequent value changes, the compression achieved by RLE may be limited. The time complexity is O(n). 

### Our Runlength Encoding implementation

We counted the number of the same elements in one dimension only and outputted whenever we encountered the end of a block or a different element. 

### Interface

### Complexities

### Future developments

2D and 3D runlength encoding may be considered in the next few sprints for a larger parent block. For the current sprint only small parent blocks are considered, thus, a higher dimension of runlength encoding is less efficient. 