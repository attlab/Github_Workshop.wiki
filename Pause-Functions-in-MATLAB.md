## MATLAB's basic timing functions
Matlab's built-in pause functions can be a bit finicky so we can define our own function using `tic` and `toc` since these are Matlab's best timers. 
```matlab
function delay(seconds)
    % seconds = delay time in seconds
    tic; 
        while toc < seconds
    end
end
```
Other options are the `pause()` [sec], `java.lang.Thread.sleep()` [msec], and `timer()` [sec] functions, but their variability in time execution increases as you instruct Matlab to increase their execution frequency.