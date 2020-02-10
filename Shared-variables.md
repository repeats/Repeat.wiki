Shared variables
================

As mentioned in [[Getting started|Getting-started]], shared variables section, shared variables can be read by all tasks and written to by all tasks. This allows us to pass data between tasks, and invoke one task from another.

By combining with the [[CLI|Command-Line-Interface-(CLI)]], we can pass the execution context (and related data) to the task being invoked by setting the value of the variable just before we invoke the task.