## MATLAB's basic timing functions

Consider the following functions: `pause()`, `sleep()`, `timer()`. These are common and simple to use, but they can be a quite unreliable if your experiments rely on accurate timing, so use them with caution. This post is specifically referring to the error in the function's intent (i.e., `pause(.01)` tells MATLAB to stop doing stuff for `10ms` but in reality that number may be `10.5ms` or `9.8ms`).

#### `tic` and `toc`
These functions are the most accurate available in MATLAB because they've been decoupled from `clock` and have been improved with the purpose of being the highest-resolution timers. For example: 
```matlab
>> tic; toc
Elapsed time is 0.000010 seconds.
```
Other timing functions, such as the ones analyzed below, usually involve various tasks that take variable time, depending on the state of your machine at some time. As a result, these functions tend to have inaccuracies. One example is the `pause()` function that stops MATLAB from doing most other tasks and causes delays, while `timer()` will execute while MATLAB continues to run the rest of the script and callback the timer function according to the definition of the timer object. 

## Testing Accuracy with Frequency Tasks
`pause()` and `sleep()`: approximate error of function execution frequency by computing execution time + explicit delay and comparing it to the intended frequency. `timer()` uses a callback function so it executes the timer function `trials` times and returns the time between executions with `t.AveragePeriod`. This can be beneficial because we don't need a delay function within our timer function (`TimerFcn` = `tic; toc;`). `timer()` is interrupted by anything in your script following the start of the timer, so we need a `wait()` function to prevent timing confounds. 

## Here is the code used to test the functions
```matlab
% Testing Pause vs. Sleep vs. Timer functions for setting periods programmatically
clear;
trials = 100;
frequency = 10:10:100; % {10, 20, ..., 100}
period = 1./frequency;  % define periods/durations
 
% pre-allocate error vectors
pauseError = zeros(size(period));
sleepError = zeros(size(period));
timerError = zeros(size(period));

% Measure accuracy across periods
for p = 1:size(period,2)
    
    % Measure Matlab's pause() accuracy
    tPause(trials) = 0;  % pre-allocate
    for i = 1:trials
       tic
       pause(period(p));                        % Note: pause() accepts [Secs] period
       tPause(i) = toc;
    end
    

    % Measure Java's sleep() accuracy
    tSleep(trials) = 0;  % pre-allocate
    for i= 1:trials
       tic
       java.lang.Thread.sleep(period(p)*1000);  % Note: sleep() accepts [mSecs] period
       tSleep(i) = toc;
    end

    % Measure MATLAB Timer's accuracy. Note: time() accepts [Secs] period
    t = timer('TimerFcn', 'tic; toc;','Period', period(p),...
        'ExecutionMode', 'fixedRate','TasksToExecute', trials);
    start(t); wait(t); % let timed task execute before interrupting
    
    % Compute mean percent error of period
    pauseError(p) = 100*abs((mean(tPause)-period(p))/period(p));
    sleepError(p) = 100*abs((mean(tSleep)-period(p))/period(p));
    timerError(p) = 100*abs((t.AveragePeriod-period(p))/period(p));
end
%% Results, plot a pretty graph
plot(frequency, pauseError, frequency, sleepError, frequency, timerError);
xlabel('Frequency')
ylabel('Percent Error')
title(['Average Percent Error Over ', num2str(trials), ' Trials'])
legend('Pause','Sleep', 'Timer')
set(findall(gca, 'Type', 'Line'),'LineWidth',2);
```
[[https://github.com/attlab/Github_Workshop/blob/master/images/timing_errors.png]]


**Happy timing! **