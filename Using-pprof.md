If you're ever running a simulation for more than an hour, or even remotely considering running it on a different machine to speed it up, you should profile your code *at least once* to find the low-hanging optimizations.

Basically every coding language will have some way to tap into pprof. The steps are:

1. Add a pprof wrapper somewhere inside your `main` function.
2. Run your `main` function, which, thanks to the wrapper, will save a .pprof file.
3. Run some sort of pprof-output-visualizer directed at that .pprof output file.

Once you have that up and running, see if any one function call is taking >80% of your runtime (this will usually be the case). It's not worth optimizing any other parts of your code, but if you can decrease the big O of that one function you might be able to speed up your code at least 4x if not way more.