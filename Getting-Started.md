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


### Command: `/create_currency`
**Description:** Creates a new currency. *(ONE TIME ONLY)*

**Usage:**
```
/create_currency name:<currency_name> ticker:<ticker_symbol> initial_supply:<amount>
```

### Parameters:
- `name`: The name of your currency. (String)
- `ticker`: A ticker symbol (3 or 4 characters long, no symbols or numbers). (String)
- `initial_supply`: The amount of money you want to mint initially. (Float)

### Permissions:
- **Administrator only**: You must have admin privileges to create a currency.
- **Server Only**: This command cannot be used in direct messages. It must be executed in a server.

### Validation Rules:
1. **Ticker Format**:
   - The ticker must be between 3 to 4 letters long.
   - The ticker cannot contain symbols or numbers.
2. **Blacklist Check**:
   - The ticker must not be on the blacklist.
3. **Decimal Precision**:
   - Initial supply can have a maximum of 4 decimal places.
4. **Initial Supply Limit**:
   - Must be greater than 0.0001 and less than 999,999,999,999,999.

### Success Response:
```
✅ Currency {name} ({ticker}) has been created successfully!
```

### Error Responses:
- **Not in Server**:
   ```
   ** Use this command in your server. **
   ```
- **No Admin Privileges**:
   ```
   ** You must be the admin of the server to create a currency. **
   ```
- **Invalid Ticker Format**:
   ```
   > ## ⛔ Failed to create a currency
   > ⚠️ Your ticker is not a valid format.
   > `Make sure that your ticker doesn't contain symbols or numbers.`
   > `Tickers should be 3 or 4 letters long.`
   ```
- **Ticker Blacklisted**:
   ```
   > ## ⛔ Failed to create a currency
   > ⚠️ Your ticker was found in a blacklist.
   > Make sure your ticker does not exist yet anywhere.
   ```
- **Excessive Decimal Places**:
   ```
   > ## ⛔ Failed to create a currency
   > ⚠️ Maximum of 4 decimal places only.
   ```
- **Invalid Initial Supply**:
   ```
   > ## ⛔ Failed to create a currency
   > ⚠️ Initial supply should be less than 999,999,999,999,999 or greater than 0.0001.
   ```

### Common Failures:
- **Existing Currency by User**:
   ```
   > ## ⛔ Failed to create a currency ⛔
   > ⚠️ You have already created a currency.
   > ⚠️ Ensure the currency name does not already exist.
   ```
- **Server Already Has a Currency**:
   ```
   > ## ⛔ Failed to create a currency
   > ⚠️ Server already has a currency.
   ```

### Exception Handling:
If something goes wrong internally, the bot will return:
```
Something went wrong: <error_message>
``` 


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

Here's a Discord-style markup documentation for the `transfer` command:

### Command: `/transfer`
**Description:** Transfers a specific amount of currency to a receiver's address.

**Usage:**
```
/transfer receiver_address:<address> amount:<amount>
```

### Parameters:
- `receiver_address`: The receiver's wallet address (String).
- `amount`: The amount of currency to transfer. (Float)

### Validation Rules:
1. **Decimal Precision**:
   - The amount can have a maximum of 4 decimal places.
2. **Amount Range**:
   - The amount should not be below 0.0001 or above 999,999,999,999,999.

### Confirmation Step:
After providing the `receiver_address` and `amount`, the bot will confirm the transfer with a message:

```
## ⚠️ You are about to transfer ***<amount>*** of ***<currency_name>(<currency_ticker>)*** to the receiver address: <receiver_address>

### Click confirm to transfer.
```

Buttons:
- **Confirm**: Completes the transfer.
- **Cancel**: Cancels the transfer.

### Success Response:
Upon successful transfer:
```
> ## ✅ TRANSFER COMPLETED
> Transaction Receipt UUID:
> **<receipt_id>**

> 💸 You Received <amount> of <currency_name>(<currency_ticker>)
> 🧾 Transaction Receipt UUID: <receipt_id>
```

### Error Responses:
- **Invalid Decimal Places**:
   ```
   > ## ⚠️ Maximum number of decimal places is reached (4 max)
   ```
- **Invalid Amount Range**:
   ```
   > ## ⚠️ Amount should not be below 0.0001 and above 999,999,999,999,999
   ```
- **Invalid Receiver Address**:
   ```
   > ## ⛔ TRANSFER FAILED ⛔
   > ⚠️ **Receiver address doesn't exist**
   ```
- **Non-Existent Sender Address**:
   ```
   > ## ⛔ TRANSFER FAILED ⛔
   > ⚠️ **Your address in this currency doesn't exist**
   ```
- **Insufficient Funds**:
   ```
   > ## ⛔ TRANSFER FAILED ⛔
   > ⚠️ **Insufficient Funds**
   ```
- **Sending to Own Address**:
   ```
   > ## ⛔ TRANSFER FAILED ⛔
   > ⚠️ **You cannot send funds to your own address**
   ```
- **Invalid Amount (Zero or Negative)**:
   ```
   > ## ⛔ TRANSFER FAILED ⛔
   > ⚠️ **Amount (<amount>) cannot be less than or equal to zero**
   ```

### Cancel Response:
If the user cancels the transfer:
```
Cancelled
```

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

Here's a Discord-style markup documentation for both the `/trade` and `/trade_cancel` commands:

---

### Command: `/trade`
**Description:** Facilitates buying or selling currencies on the market.

**Usage:**
```
/trade trade_type:<buy|sell> base_ticker:<base_currency> quote_ticker:<quote_currency> price:<price> amount:<amount>
```

#### Parameters:
- `trade_type`: Choose either "BUY" or "SELL".
- `base_ticker`: The ticker of the base currency you want to trade.
- `quote_ticker`: The ticker of the quote currency.
- `price`: The price you're willing to pay for one unit of the base currency.
- `amount`: The amount of the base currency you want to buy or sell.

#### Validation Rules:
1. **Price and Amount Range**:
   - Values should be between `0.0001` and `999,999,999,999,999`.
2. **Decimal Precision**:
   - Both price and amount can have a maximum of 4 decimal places.
3. **Spread Limit**:
   - If the price exceeds the spread limit (1000 units) from the market's bid/ask price, the trade will not be accepted.

#### Trade Flow:
- **BUY** or **SELL**: The bot will determine the type of trade based on the selected option.
- **Successful Listing**:
  ```
  > ## ✅Buy Order listed
  > ⚠️ Copy this: `Trade Number: <trade_number>`
  > `Note: If list takes too long to fulfill, consider adjusting the price and/or amount.`
  ```
- **Immediate Fulfillment**:
  ```
  > ### ✅Bought <base_ticker> for <price> <quote_ticker>
  ```

#### Error Responses:
- **Invalid Price or Amount**:
   ```
   > ⚠️ Initial supply should be less than 999,999,999,999,999 or greater than 0.0001.
   ```
- **Invalid Decimal Places**:
   ```
   > ⚠️ Maximum of 4 decimal places only.
   ```
- **Insufficient Funds**:
   ```
   > ## ❌Trade failed
   > ### Insufficient Funds
   ```
- **Non-Existent Tickers**:
   ```
   > ## ⛔ Trade failed
   > ### Base or Quote ticker does not exist
   ```

#### Notifications:
- If the trade is fulfilled:
  ```
  > ## 💱✅ Your Trade (№ <trade_number>) has been fulfilled.
  ```

---

### Command: `/trade_cancel`
**Description:** Cancels a previously listed trade order.

**Usage:**
```
/trade_cancel trade_number:<trade_number>
```

#### Parameters:
- `trade_number`: The number of the trade to cancel (provided when the trade is listed).

#### Responses:
- **Successful Cancellation**:
  ```
  > ## 📪 Trade Order Closed
  ```
- **Trade Not Found**:
  ```
  > ## ⛔ Fail to Close trade
  > ### ⚠️ Trade doesn't exist!
  ```
- **Unauthorized Closure**:
  ```
  > ## ⛔ Fail to Close trade
  > ### ⚠️ Trade is not yours!
  ```




### Currency Pairs

* A [currency pair](https://www.investopedia.com/terms/c/currencypair.asp) is the quotation of two different currencies, with the value of one currency being quoted against the other. The first listed currency of a currency pair is called the [base currency](https://www.investopedia.com/terms/b/basecurrency.asp), and the second currency is called the [quote currency](https://www.investopedia.com/terms/q/quotecurrency.asp).Here’s the Discord-style markup documentation for the `/trade_list` command:

---

### Command: `/trade_list`
**Description:** Lists active trades in a specific market, showing either buy or sell orders for a chosen pair of currencies.

**Usage:**
```
/trade_list base_ticker:<base_currency> quote_ticker:<quote_currency> trade_type:<buy|sell> [page:<page_number>]
```

#### Parameters:
- `base_ticker`: The ticker symbol for the base currency in the trade (e.g., `BTC`, `ETH`).
- `quote_ticker`: The ticker symbol for the quote currency in the trade (e.g., `USD`, `EUR`).
- `trade_type`: Specifies whether to list "BUY" or "SELL" orders.
- `page` (optional): The page number of the trade list, default is `1`.

#### Example:
```
/trade_list base_ticker:BTC quote_ticker:USD trade_type:BUY page:2
```

#### Responses:
- **No Active Trades**:
  ```
  > ### No active trades found
  ```

- **List of Trades**:
  ```
  > `TRADE LIST (BUY ORDERS)`
  > `==========`
  > `Trade No. 12345`
  > `Wants to BUY`
  > `0.5 BTC`
  > `For the price of 50,000 USD`
  > `==========`
  > `PAGE 1`
  > `==========`
  ```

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




