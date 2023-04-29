### Solution
1. Install Nsight Compute. 
2. Generate binaries for code you want to analyse.
3. Generate reports.
   ```
   /NVIDIA-Nsight-Compute-2021.2/ncu -o profile_test_div -f -k "divergence_code" --target-processes all --section "WarpStateStats" --section "SourceCounters" --launch-count 1 ./div.out
   /NVIDIA-Nsight-Compute-2021.2/ncu -o profile_test_nodiv -f -k "no_divergence_code" --target-processes all --section "WarpStateStats" --section "SourceCounters" --launch-count 1 ./nodiv.out
   ```
4. View reports through UI.
   ```
   /NVIDIA-Nsight-Compute-2021.2/ncu-ui
   ```

### References
1. [Profiling GPU code with NSIGHT systems](https://compchemjorge.wordpress.com/2021/01/18/profiling-gpu-code-with-nsight-systems/)