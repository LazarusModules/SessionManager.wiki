# The Lazarus Framework Session Manager

The Lazaraus Framework Session Manager is a Sessions Handler Module designed to work with the Lazarus Framework.
The Session Manager Module is designed to replace the Standard File Based Session Handler instead the sessions are stored within the database allowing for extra options and Additional Controls.

# usage 
in order to use this Script simply call 

```
use Lazarusphp/SessionManager
```
```
$sessions = new Sessions();
```
# Known Issues

When trying to do a garbage collection within session handler pdo returns an error stating not enough parameters found even though the parameter count matches the sql statment.

