Shared variables
================

As mentioned in [[Getting started|Getting-started]], shared variables section, shared variables can be read by all tasks and written to by all tasks. This allows us to pass data between tasks, and invoke one task from another.

By combining with the [[CLI|Command-Line-Interface-(CLI)]], we can pass the execution context (and related data) to the task being invoked by setting the value of the variable just before we invoke the task.

Namespace
=========

If there are a very limited amount of shared variables, using the default "global" namespace is fine. However, when there is a large amount of shared variables, it is useful to segment variables by namespace for better management. Each namespace can define a logical group of variables (for example, all variables that belong to a task, or a group of tasks). In addition to invoking a task by changing a single variable, a task activation can be specified so that the task is invoked on changes to any variable within a namespace, or even all variables globally (though less recommended).

