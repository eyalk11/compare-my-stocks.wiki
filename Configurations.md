## Configurations in trader workstation 

![image](https://github.com/eyalk11/compare-my-stocks/assets/72234965/a4f5e317-41b0-4875-9e47-4be5de0ca3eb)

Mark the first one (Enable ActiveX and Socket Clients).
You can also enable read only API and restrict it to host only.

Notice that the port matches PORTIB in the configuration (myconfig.yaml) 
```
IBConnection: !IBConnectionConf
  ADDPROCESS: ibsrv.exe
  HOSTIB: 127.0.0.1
  PORTIB: 7596
```