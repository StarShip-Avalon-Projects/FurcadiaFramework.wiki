# FileLogOutput.Log Method 
This stuff is still in the planning stages. Any questions or Comments are welcome. _**\[This is preliminary documentation and is subject to change.\]**_

Logs the specified log message to the file.

**Namespace:**&nbsp;<a href="N_Furcadia_Logging">Furcadia.Logging</a><br />**Assembly:**&nbsp;FurcadiaLib (in FurcadiaLib.dll) Version: 2.19.PreAlpha 43

## Syntax

**C#**<br />
``` C#
public void Log(
	LogMessage logMsg
)
```

**VB**<br />
``` VB
Public Sub Log ( 
	logMsg As LogMessage
)
```

**VB Usage**<br />
``` VB Usage
Dim instance As FileLogOutput
Dim logMsg As LogMessage

instance.Log(logMsg)
```

**C++**<br />
``` C++
public:
virtual void Log(
	LogMessage logMsg
) sealed
```

**F#**<br />
``` F#
abstract Log : 
        logMsg : LogMessage -> unit 
override Log : 
        logMsg : LogMessage -> unit 
```


#### Parameters
&nbsp;<dl><dt>logMsg</dt><dd>Type: <a href="T_Furcadia_Logging_LogMessage">Furcadia.Logging.LogMessage</a><br />The log MSG.</dd></dl>

#### Implements
<a href="M_Furcadia_Logging_ILogOutput_Log">ILogOutput.Log(LogMessage)</a><br />

## See Also


#### Reference
<a href="T_Furcadia_Logging_FileLogOutput">FileLogOutput Class</a><br /><a href="N_Furcadia_Logging">Furcadia.Logging Namespace</a><br />