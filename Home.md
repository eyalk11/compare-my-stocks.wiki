Welcome to the compare-my-stocks wiki!

Some topics will be covered.

## Configuration files

The app tries to locate each file needed for operation, including the config file 
in the following locations (by priority): 

```
$COMPARE_STOCK_PATH, curdir (of running), ~/.compare_my_stocks,/etc/compare_my_stocks, installdir
```

The install dir contains inside data default files used by default. 
Those files are better copied into ~/.compare_my_stocks  (or other options), and customized there.

`myconfig.py` is the configuation file to edit.
