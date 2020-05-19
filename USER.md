- When I changed the user to a non-root user, I got the following _error_:
```
(13)Permission denied: AH00072: make_sock: could not bind to address 0.0.0.0:80
```

- When I changed the user back to the root user, I got the following _warning_:
```
WARNING: When running as the 'root' user, it is required that the options 
exp                | '--user' and '--group' be specified to mod_wsgi-express. These should
exp                | define a non 'root' user and grou> p under which the Apache child worker
exp                | processes and mod_wsgi daemon processes should be run. Failure to specify
exp                | these options will result in Apache and/or the mod_wsgi daemon processes
exp                | failing to start. See the mod_wsgi-express documentation for further
exp                | information on this restriction.
exp                | 
exp                | /tmp/mod_wsgi-localhost:8000:0/apachectl: line 63: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)
exp                | AH00526: Syntax error on line 17 of /tmp/mod_wsgi-localhost:8000:0/httpd.conf:
exp                | Error:\tApache has not been designed to serve pages while\n\trunning as root.  There are known race conditions that\n\twill allow any local user to read any file on the system.\n\tIf you still desire to serve pages as root then\n\tadd -DBIG_SECURITY_HOLE to the CFLAGS env variable\n\tand then rebuild the server.\n\tIt is strongly suggested that you instead modify the User\n\tdirective in your httpd.conf file to list a non-root\n\tuser.\n
```
- Since the first one was an _error_ and the second one was a _warning_, I ended up not using the `USER $MOD_WSGI_USER` instruction and instead added `--user` and `--group` flags to `mod_wsgi-express` command.
- Reference: https://pypi.org/project/mod-wsgi/#running-mod-wsgi-express-as-root