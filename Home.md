# To-Do List for QLens

# Short-term items:
- [ ] For any given fit, should have an option to calculate the reduced chi-square based on the number of data constraints and model parameters.

# Long-term items:
- [ ] Write comprehensive user manual
- [ ] Implement analytic source profile mode for pixel image fitting (as opposed to pixellated source mode)
- [ ] Develop fully adaptive source pixel grid, as an alternative to the adaptive Cartesian grid currently used
- [X] Allow for multiple lens plane configurations, i.e. multiple lenses at different redshifts
- [ ] Develop Python wrapper for command-line interface
- [ ] Develop gui & plotting (e.g. with matplotlib) to replace system calls to gnuplot
- [ ] Include full pixel covariance matrix as an option
- [ ] Instead of re-allocating grid (used to search for point images) with every likelihood evaluation, just allocate all cells up to some max # of levels, then "activate" cells as needed...this will be more parallelizable if only analytic lens models are being used (because in that case, memory access becomes the bottleneck). (Very low priority)
