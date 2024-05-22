# Getting Started

We appreciate your choice to engage with our bot SMITE. Upon initial interaction, several users have conveyed a sense of ambiguity surrounding the utilization and capabilities of the commands provided. In response to this feedback, we aim to enhance user experience by offering a comprehensive guide that outlines the step-by-step process for effectively utilizing the bots functionalities.

***

### Add the app

In order to start using SMITE. go to our discord server and add SMITE either in your server (your nation's server) or **"try it now"** if you do not want to create a currency (more on that later)

**Click the _Add App_ button**

![image](https://github.com/psg4220/SMITE/assets/73107844/f293b95f-cf49-4249-937f-bcefa6694c76)

**Click _Add to Server_ (for currency creation)**

![image](https://github.com/psg4220/SMITE/assets/73107844/1b9b76a9-73c4-4f5d-802e-d6f99b7ae635)

The app uses slash commands. By typing just a `/` you can choose commands that you wish to use

![image](https://github.com/psg4220/SMITE/assets/73107844/6b8ef3d1-c7fa-45fb-868d-f9f2460a7c55)

NOTE: Some users report that they can't use slash commands.
Try this:
**settings -> accessibility -> disable “use the legacy chat input"**

***

### Currency Creation

In order to create a currency you must use the **_/create_currency_** command

**(PLEASE NOTE THAT CURRENCIES CANNOT BE DELETED BUT YOU CAN EDIT THEIR NAME AND TICKER)**


![image](https://github.com/psg4220/SMITE/assets/73107844/f54cfa3a-c3b9-4f87-ac12-8ff4241f39ce)

The command above shows that you need to input 3 things
1. Name: The name of your currency `ex. United States Dollar`
2. Ticker: The ticker of your currency `ex. USD`
3. Initial Supply: How many money will you print upon creation `ex. 1000000`


***


### Transfer Funds

To transfer funds (Send money), you will need to get the address of the receiver.

![image](https://github.com/psg4220/SMITE/assets/73107844/1ab69909-88f3-4317-bd20-6ec5963bf9fa)

In order to get the receiver address, you must ask the one that you sending your money to,
to execute /address into the SMITE bot.

![image](https://github.com/psg4220/SMITE/assets/73107844/07de351f-8782-4192-b644-0ec3903533bd)

The receiver should enter either the **name of your currency** or the **ticker**

To enter a ticker just simply add `$` at the start of your input like this:

![image](https://github.com/psg4220/SMITE/assets/73107844/c5d8ab60-c466-46e4-973e-51ac5eb76896)

But if you want to enter a name, simply just put the whole name:

![image](https://github.com/psg4220/SMITE/assets/73107844/117522c4-6855-4a5e-bfb8-fe4120b7c587)

Once you've entered the currency at the `/address` the result will be this:

![image](https://github.com/psg4220/SMITE/assets/73107844/2efbf7f4-13d3-47a2-9c08-f26a74346f68)

It looks like it didn't show the address, but the receiver needs to click it to **unhide** it.

![image](https://github.com/psg4220/SMITE/assets/73107844/46bda506-1caf-4820-bc68-ece17a902fa6)

Now that you got the address you can now input it into the receiver_address field

![image](https://github.com/psg4220/SMITE/assets/73107844/ba271614-f35f-414a-beb1-105c8a098a62)


***
### Trading

To be able to exchange foreign micronational currencies, the `/trade` command will list or fulfill your trade.

There are 3 stages of a trade.

* Trade Listed
* Trade Partially Fulfilled
* Trade Fulfilled


**Trade Listed** means that a trade didn't find any matching trades, So the bot just listed your trade into the market for people to buy or sell it to.

**Example:**

_You keep finding buyers for your apples but you didn't find one._

_So you put your apples at a stall to sell it and see if people will buy it._

**Trade Partially Fulfilled** means that some of the amount was fulfilled. Therefore the trade was not yet closed.

**Example:**

_You have 5 apples. A buyer buys 2. You still have 3 apples._

_Therefore you're still not finished selling and stayed at your stall._

**Trade Fulfilled** means that all of the trades was fulfilled.

**Example:**

_You have 2 apples. A buyer buys 2. You have 0 apples._

_Therefore you're finished and left the stall_


Now if you want to trade currencies to one another, you will need to specify a currency pair (AKA trading pair, ticker pair)

**Example:**

Lets say you have 2 currencies

**NCTD and XCEN**


The ticker you chose is:

_**NCTD/XCEN**_

**NCTD** is the _base_ while **XCEN** is **the _quote_**

**This simply means that, how many XCEN does it take to buy 1 NCTD** 


# To be continued





