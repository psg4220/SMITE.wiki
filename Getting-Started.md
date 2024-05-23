# Getting Started

We appreciate your choice to engage with our bot SMITE. Upon initial interaction, several users have conveyed a sense of ambiguity surrounding the utilization and capabilities of the commands provided. In response to this feedback, we aim to enhance user experience by offering a comprehensive guide that outlines the step-by-step process for effectively utilizing the bots functionalities.

***

## Add the app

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

## Currency Creation

In order to create a currency you must use the `/create_currency` command

**(PLEASE NOTE THAT CURRENCIES CANNOT BE DELETED BUT YOU CAN EDIT THEIR NAME AND TICKER)**


![image](https://github.com/psg4220/SMITE/assets/73107844/f54cfa3a-c3b9-4f87-ac12-8ff4241f39ce)

The command above shows that you need to input 3 things
1. Name: The name of your currency `ex. United States Dollar`
2. Ticker: The ticker of your currency `ex. USD`
3. Initial Supply: How many money will you print upon creation `ex. 1000000`


***


## Transfer Funds

To transfer funds (Send money), you will need to get the address of the receiver.

![image](https://github.com/psg4220/SMITE/assets/73107844/8fad795c-0dda-4455-aca2-4305c1765b8d)

In order to get the receiver address, you must ask the one that you sending your money to,
to execute /address into the SMITE bot.

![image](https://github.com/psg4220/SMITE/assets/73107844/9cd3a14e-0ab7-485b-98f2-b2f1af3f7501)

The receiver should enter either the **name of your currency** or the **ticker**

To enter a ticker just simply add `$` at the start of your input like this:

![image](https://github.com/psg4220/SMITE/assets/73107844/8f5dcd18-147e-4d8c-8ef5-fcd2ccc8417d)

But if you want to enter a name, simply just put the whole name:

![image](https://github.com/psg4220/SMITE/assets/73107844/af57d45f-9c64-4eab-92da-6e5d2c80c85a)

Once you've entered the currency at the `/address` the result will be this:

![image](https://github.com/psg4220/SMITE/assets/73107844/12241d5c-24dc-43eb-9fc3-be53d244b15f)

At first. It looks like it didn't show the address, but the receiver needs to click it to **unhide** it.

![image](https://github.com/psg4220/SMITE/assets/73107844/ed13f2da-eb7d-4873-b064-b0b544a1059e)

Now that the receiver got the address, The receiver can send the address to you so that you can input it into the receiver_address field

![image](https://github.com/psg4220/SMITE/assets/73107844/ba271614-f35f-414a-beb1-105c8a098a62)


***

## View Balance

To view your balance, simply just execute the `/balance` command

You can search by ticker. Just add `$` at the start of the ticker

![image](https://github.com/psg4220/SMITE/assets/145983816/f0fae5f7-8d97-461e-a7fe-a25d3e95ce96)

Or you can just search the name

![image](https://github.com/psg4220/SMITE/assets/145983816/4f8d5067-5dc4-4745-898d-5e380e7d9f6c)

***

## Trading

To be able to exchange foreign micronational currencies, the `/trade` command will list or fulfill your trade.
But first, you must understand how trades work.

**NOTE: Users find difficulty to use this command. Please read the examples and methods below. If you still didn't get it, feel free to chat PSG420 at our discord server.**

**There are 3 stages of a trade.**

* Trade Listed
* Trade Partially Fulfilled
* Trade Fulfilled


### Trade Listed

* **Trade listed means that a trade didn't find any matching trades, So the bot just listed your trade into the market for people to buy or sell it to.**

**Example:**

> _You keep finding buyers for your apples but you didn't find one._

> _So you put your apples at a stall to sell it and see if people will buy it._

### Trade Partially Fulfilled

* **It means that some of the amount was fulfilled. Therefore the trade was not yet closed.**

**Example:**

> _You have 5 apples. A buyer buys 2. You still have 3 apples._

> _Therefore you're still not finished selling and stayed at your stall._

### Trade Fulfilled 

* **It means that all of the trades was fulfilled.**

**Example:**

> _You have 2 apples. A buyer buys 2. You have 0 apples._

> _Therefore you're finished and left the stall_

### Currency Pairs

* A [currency pair](https://www.investopedia.com/terms/c/currencypair.asp) is the quotation of two different currencies, with the value of one currency being quoted against the other. The first listed currency of a currency pair is called the [base currency](https://www.investopedia.com/terms/b/basecurrency.asp), and the second currency is called the [quote currency](https://www.investopedia.com/terms/q/quotecurrency.asp).

Now if you want to trade currencies to one another, you will need to specify a currency pair (AKA trading pair, ticker pair)

**Example:**

Lets say you have 2 currencies

**NCTD and XCEN**


The ticker you chose is:

_**NCTD/XCEN**_

**NCTD/XCEN** means that **NCTD** is the _base_ while **XCEN** is **the _quote_**

* **This simply means that, how many XCEN does it take to buy 1 NCTD** 

* **Or in other words, how much is the price of 1 NCTD in XCEN**

### Placing a trade

Using `/trade` you can list your currency at a specific market.

Using the example last time. I will show you how to **BUY** or **SELL** currencies using this command.

**Example:**

Lets say you got a balance of **1000 XCEN** and you want 10 NCTD.

And your currency pair of choice is NCTD/XCEN

To begin. Go and execute `/trade_list`

![image](https://github.com/psg4220/SMITE/assets/73107844/8a3e4493-a1ba-48c8-9f22-e0d093d8bcb4)

Now as you can see, the trade_type is **SELL** since we want to show the **people who wants to sell NCTD**

If you enter this command it will show you this.

![image](https://github.com/psg4220/SMITE/assets/73107844/b3daf124-9bbe-4c09-ab35-9e921a6d979e)

This will show you the active trades at the moment.

TIPS: 
* You need to always chose the **FIRST TRADE** which in this example is `Trade No. 4`
* If you trade greater than the amount of the top trade. It will list it.

So, now that you saw the top trade. You chose the price **10.5 XCEN** and construct your trade.

![image](https://github.com/psg4220/SMITE/assets/73107844/46be5c0a-583f-4bb5-af12-49742e4e2c46)

**What does this meant?**

This command says that you want to **BUY** **10 NCTD** for the price of **10.5 XCEN** per **NCTD**

If you execute this command, it will deduct **105 XCEN** at your balance, and add **10 NCTD**

**What if I sell?**

The command below means that you want to **SELL** **10 NCTD** for the price of **10.5 XCEN** per **NCTD**

![image](https://github.com/psg4220/SMITE/assets/145983816/ff4e4d2c-5746-4877-a828-1b936e532e8a)

Then if you execute this command, you will receive **105 XCEN** at your balance, and deduct **10 NCTD**

![image](https://github.com/psg4220/SMITE/assets/73107844/26a711c5-717f-4464-bf95-b64c79f3865f)

If it shows this, then your trade is successfully fulfilled.




