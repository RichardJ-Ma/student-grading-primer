# Document your edge case here
- To get marks for this section you will need to explain to your tutor:
1) get_stats has no specification for how to handle the case with 0 students. 
2) My implementation returns an error: no students. While returning all 0's is logically distinct it is much more interpretable to throw an error.