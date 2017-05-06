Executes specified activator with parameters.

`EXECUTE <activator> [delay] [player]`

|Parameter|Parameter value| Description |
|---------|---------------|-------------|
|`<activator>`|`activator:<ActivatorName>` Name of the EXEC-activator that should be executed. It checks it's own flags and executes it's own actions and reactions. The nesting level is unlimited |
|`[delay]` | `delay:<Time>` | How much time should pass before activator runs |
|`[player]`|`player:<PlayerSet>` | Execute activator in relation to specified player(s). |