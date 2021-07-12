# Global Timer class (Assignment for Windows Engineer role)

Imagine an application where there is a need for timer usage from different thread contexts.
To minimize the count of multiple timers usage there is a need to implement a class which will
incorporate all the timers in one place and will use only one timer internally.
Implement a class which will be used as a global timer.

The class will have the following functionality:
public functions:
``` csharp
    public interface ITimer
    {
        public const int UnlimitedRecurrence = 0;
        public const int Once = 1;

        /// <summary>
        /// Schedules a callback to be invoked at a later time, possibly multiple times
        /// </summary>
        /// <param name="interval">The time span the callback should be invoked in</param>
        /// <param name="callback">The cancellable callback</param>
        /// <param name="recurrence">How many times the callback should be invoked</param>
        /// <returns>A request token associated with the scheduled task</returns>
        TimerRequestToken Start(Action<CancellationToken> callback, TimeSpan interval, int recurrence = Once);

        /// <summary>
        /// Cancels a scheduled task, or does nothing if it has already been cancelled
        /// </summary>
        /// <param name="request">The request token associated with the scheduled task</param>
        void Cancel(TimerRequestToken request);

        /// <summary>
        /// Cancelled all scheduled tasks
        /// </summary>
        void Stop();
    }
```

## Extra
1. Please prepare some functionality to show Timer class work in action (that may be a testSuite
with different scenarios)
2. Please add several more public functionalities to the Timer class, which you think is
important.
3. If you see anything in the Task description, which you consider to be wrong, feel free to
change it, but prepare proper justification and reasoning.
4. Please try to prepare a production quality code (with comments, proper variable names, etc.).