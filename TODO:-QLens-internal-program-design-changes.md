
Structural problems in QLens that should be fixed in summer 2019 before making Python wrapper:

- [ ] There is too much inheritance in the Lens class. Nearly all the inherited classes could instead be created
as specific objects in the Lens class; it is more transparent and object-oriented to do it this way. Also,
There is no reason to have *two* different random number generators (the rand.cpp vs. random.cpp classes). You
should just switch everything to the random.cpp classes.

- [ ] The command-line interface needs to be redone so it is more transparent, and more of the lens model initialization
should be done from within the lens model classes. Many things should be moved to separate functions rather than
inside the giant "if-then" statement in commands.cpp. Although the lens model classes should not be managing the
output, they can pass error codes back and then the output is given from the commands.cpp file. It needs to be much
simpler to put in new lens models!

- [ ] It is confusing to have upper/lower limits for MC routines separate from the plimits for optimizers. The limits
should all be handled by the ParamSettings structure.

- [ ] It needs to be simpler to add new parameters beyond the lens models, like h0, omega_m etc. without such
a huge amount of redundancy. Probably pointers in the Lens class should do the job for these. Make it so that
extra parameters like these can be added/removed without screwing up the order in ParamSettings.

- [ ] The extension or reduction of pointer lists (like sourcepts_fit, e.g.) should probably be handled in a separate function(s) which is called, rather than repeating this kind of code again and again (ugly, no one should have to look at it!). Templates could be used so that it accepts different types, or else just do different versions using different types.

- [ ] The use of the Vector container class (ivector, dvector) should probably just be eliminated entirely.
