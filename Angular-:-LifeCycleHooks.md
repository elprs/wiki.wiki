###  ngOnChanges 
The first phase, the first hook we can hook into is ngOnChanges and this may actually be executed
multiple times, it's executed right at the start when a new component is created but thereafter, it's
also always called whenever one of our bound input properties changes
and with that, I mean properties decorated with @input,
so whenever these properties received new values.