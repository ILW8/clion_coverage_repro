# Setup steps
## Baseline
1. Load CMake project
2. Run "Run `clion_coverage_repro` with Coverage" with `Debug` CMake profile.
3. Allow CLion to prompt to "Fix and rerun" after no code coverage data is found
4. Observe that coverage data is loaded and the Coverage panel shows up automatically.
## Bad case
5. Close the coverage tab opened from step 3.
6. Select the `clion_coverage_repro (contains : character)` run profile
7. Run "Run `clion_coverage_repro (contains : character)` with Coverage" with the newly created `Debug-Coverage` profile from step 3.
8. Observe that no coverage data is loaded and the Coverage tab doesn't open.
