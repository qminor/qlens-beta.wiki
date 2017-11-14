# To-Do List for QLens

# Short-term items:
- [ ] Implement analytic solution for deflection of axially symmetric (q=1) Sersic profile (e.g. from Baltz et al. 2008). The axially symmetric solution for the deflection is used to calculate the potential for a non-symmetric Sersic lens, hence this would make calculating time delays much faster.
- [ ] Implement command to write best-fit lens/source model to script so that it can be immediately reloaded and used at a later time
- [ ] Allow for different image position error along x- versus y- directions

# Long-term items:
- [ ] Write comprehensive user manual
- [ ] Implement analytic source profile mode for pixel image fitting (as opposed to pixellated source mode)
- [ ] Develop fully adaptive source pixel grid, as an alternative to the adaptive Cartesian grid currently used
- [ ] Allow for multiple lens plane configurations, i.e. multiple lenses at different redshifts
- [ ] Develop Python wrapper for command-line interface
- [ ] Develop gui & plotting (e.g. with matplotlib) to replace system calls to gnuplot
- [ ] Include full pixel covariance matrix as an option
- [ ] Instead of re-allocating grid (used to search for point images) with every likelihood evaluation, just allocate all cells up to some max # of levels, then "activate" cells as needed...this will be more parallelizable if only analytic lens models are being used (because in that case, memory access becomes the bottleneck). (Very low priority)
