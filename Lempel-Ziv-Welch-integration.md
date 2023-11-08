### What is Lempel Ziv Welch integration (LZW)

LZW Algorithm is divided into two parts: the encoding algorithm, which converts strings to integer codes, and the decoding algorithm, which does the opposite.  When the input data is processed, LZW detects repeated sequences in the data and adds them to the code table as the encoding progresses and keeps a dictionary corresponding to the longest words encountered with a list of code values. Each code from the compressed file is decoded through the code table to determine which character or characters it represents. As a result, the algorithm becomes more effective as the volume of long, repeated words in the input stream increases.

### Our Lempel Ziv Welch implementation
Our implementation creates an unordered map called mask that maps each character in the block to an integer that represents a bit mask of its occurrences in the block. It iterates over the block in a nested loop and updates the mask for each character by updating the corresponding bit to 1. It then iterates through the mask and outputs the compressed representation of a sub-block with a given character and its bit mask.

We decided to go with the approach of breaking the problem down into multiple binary compression problems instead of multi-tag compression. We 
decided that since the upcoming input data sizes are going to be more diverse in content and it would be more efficient to compress down to detail than remembering repeated patterns to save compression time.

### Complexities
Time complexity: O(1). The time it takes to compress or decompress grows linearly with the size of the input data. 
It is thus far the fastest algorithm we have implemented, before we optimised the other algorithms in terms of I/O and error logging.

## Research:
LZW Explanation:
[https://www.scaler.com/topics/lzw-compression/](https://www.scaler.com/topics/lzw-compression/)

### Future developments
The Lempel-Ziv-Welch approach has proved to be much more difficult than originally anticipated, although significant progress has still been made. The current approach for LZW does work for the Intro and Fast competition but we discovered that the concept of breaking down the problem into multiple binary compression problems can be applied to develop other algorithms which rival or better in compression such as 3D Decomposition.





