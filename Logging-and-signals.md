## Logging

thumbor uses the built-in Python logging mechanisms. In order to configure log-level check the [[Configurations]] page.

## Signals

thumbor supports the usage of KILL signals in order to safely terminate it or to restart it.

If you send thumbor's process the HUP signal (or SIGHUP in some Operating Systems), thumbor will restart the tornado server.

If you send thumbor's process the TERM signal (or SIGTERM in some OSs), thumbor will stop the tornado server and terminate.