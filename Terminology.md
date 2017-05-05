To understand further description let us clarify the terminology:
 
**Subscription** - the binding of the activator to any gaming event (getting damage, pressing a button, donning armor, clicking RMB with a specific item in hand). Thus, if the activator is subscribed to an event, it’s triggered when an event occurs.
 
[**Activator**](Activators) - set of "event-condition-action". I.e. the activator is caused by a specific event (which it is subscribed), checks for certain conditions (flags) and performs some actions.
 
[**Flag**](Flags) - condition to check.
 
[**Action**](Actions) - what makes activator after checking flags. Actions are of two types:
* **action** - executes after successful verification flags;
* **reaction** - executes after unsuccessful verification flags (if at least one flag returns false).
 
[**Placeholder**](Placeholders) - use it to determine dynamically calculated values.
 
[**Timer**](Timers) is a scheduler that triggers an activator in defined time
 