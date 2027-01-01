Adhoc task tool
==================

Adhoc task management interface for Moodle 2.7+.
This plugin allows you to report on and manage failing adhoc tasks and to monitor/test adhoc tasks during development.
It also provides CLI utilities for running large batches of adhoc tasks at once to offload from cron, for example during annual rollover.
Finally it supports custom queue plugins (e.g. beanstalk) for installations that need a little more from the adhoc queue system than a cron runner.
See queue/README.md for more information.

![Image of page] (https://cloud.githubusercontent.com/assets/4242976/9224318/55e644d6-40f9-11e5-9b02-8d7446b914d5.png)

2025071700 (X.X.0003) : Coding style: the PSR12 operator spacing rules are now disabled at the top of the PHP files, as string concatenations are
written without spaces. No functional change.

2025071700 (X.X.0004) : Coding style: useless MOODLE_INTERNAL checks are removed from the PHP files that only declare a class.
Coding style: MOODLE_INTERNAL checks are added or moved before the first instruction of the included PHP files.

2025071700 (X.X.0005) : Coding style: phpcs and phpmd fixes (docblocks, short arrays, language strings order, unused
variables...). No functional change.

2025071700 (X.X.0006) : Coding style: multi-line calls, class braces, control structures and switch cases now follow the
PSR12 rules. No functional change.
