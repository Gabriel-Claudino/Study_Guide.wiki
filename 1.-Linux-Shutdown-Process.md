* All users are notified that the system will be going down, preferably giving them some reasonable advanced warning.
* All running processes are sent a signal telling them to terminate, allowing them time to exit gracefully, provided the program has made provisions to do so.
* All subsystems are shut down gracefully, via the commands they provide for doing so.
* All remaining users are logged off, and remaining processes are killed.
* File system integrity is maintained by completing all pending disk updates.
* Depending on the type of shutdown, the system moves to single-user mode, the processor is halted, or the system is rebooted.