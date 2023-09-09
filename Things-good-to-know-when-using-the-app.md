
This app was designed to be intuitive. However, there are subtleties,and some things are not trivial to understand. 
 
### What not working 

Earnings mode is probably completely broken. As well as theoritical profit. 
I got occasional crashes of pyside6 in python 3.9.6. Will check it further. 


### Adjusting for currency 
![image](https://github.com/eyalk11/compare-my-stocks/assets/72234965/e24d57de-285f-4baa-8995-4d31aa432666)
For every stock, historical prices are kept both in the original currency and in base currency (Usually usd). 

There are 3 modes : 
Not selected - all prices are in in their respective currencies. As usual. 
Partially selected (as in the image) - Everything is in base currency. Current Currency is ignored. 
Fully converted - If current currency is different than base currency, it adjusts the prices based on current rates. 

### Percentage and Percentage Diff 

It has meaning only when doing comparison. For each selected stock , it calculates the difference between the percentage the reference stock was changed and the reference stock `X% - REF%` .   When percentage mode describes `X/X0 / ( REF / REF0) ` as percentage. 
  


### Use groups

If `Use Groups` is on, then selected stock has no real meaning ( it should display the stocks in the groups - but you can remove or add things without an effect), but the stocks are picked based on the groups you mark . 


### Reference stocks

Stocks added to reference are included in the graph in any case. They aren't effected by filters , or unite options. 


### Filter range 
The filter ranges filters selected stocks based on either top X in terms of maximum (i.e. top 3 best), 
or 

![image](https://github.com/eyalk11/compare-my-stocks/assets/72234965/c8a5ba6e-babb-4736-b43a-3f908984f9f9)
