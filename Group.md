Combining [[repos|Repo]], [[services|Services]], and [[tools|Tools]] the `dab
group` subcommand makes it easy to orchestrate a cluster of containers to start
together.

Groups are essentially a collection of dependencies that get executed in
[FIFO][1] order. You may add repos with `dab group repos`, services using `dab
group services`, tools via `dab group tools`, and even other groups if you run
`dab group groups`.

When you start a group by executing `dab group start` it will first execute
dependencies in the following order:

1. [[groups|Group]]
1. [[services|Services]]
1. [[repos|Repo]]
1. [[tools|Tools]]
