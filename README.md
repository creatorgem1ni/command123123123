# command123123123
Command:netstat -bno | findstr /v "Microsoft"

Reveals every non-Microsoft process listening on your network. Backdoors. 
Silent updaters. Malware beaconing out. If something’s phoning home, this catches it. 
Run in Command Prompt (Admin).


Command:Get-Process | Where-Object { !$_.MainWindowTitle } | Select-Object Id, ProcessName, CPU

Lists hidden background processes with no visible windows. This is how RATs, keyloggers, 
and crypto miners stay invisible, until you check. Run in PowerShell.
