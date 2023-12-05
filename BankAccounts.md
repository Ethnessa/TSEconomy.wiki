## BankAccount Class

### Namespace
`TSEconomy.Database.Models`

### Overview
The `BankAccount` class represents a bank account in TSEconomy. It is used to manage in-game currency transactions and balances for players. Each bank account is stored in the database via either SQLite or MySQL.

### Examples

#### Retrieving a user's balance
This will print a user's balance to the console:

```csharp
using TSEconomy.Configuration.Models;
using TSEconomy.Database.Models;
using TShockAPI;

namespace Examples
{
    internal class GetBalanceOfUser
    {
        public void Example()
        {
            // fetch user john doe
            var user = TSEconomy.Helpers.GetUser("johndoe", out var onlinePlayer); // if the user account has an online player, we can utilize it as a TSPlayer, otherwise it is null

            if (user == null) return; // our user account doesn't exist

            // fetch USD
            Currency? usd = Currency.Get("usd"); // we are fetching our currency from it's internal name

            if (usd == null) // log in console if we cant find the currency
            {
                if (onlinePlayer != null)
                {
                    onlinePlayer.SendErrorMessage("'usd' doesn't exist!");
                }

                TShock.Log.ConsoleError("We could not find that currency!");
                return;
            }

            // Fetch our user's bank account
            BankAccount bankAccount = TSEconomy.Api.GetBankAccount(user.ID, usd);

            // display the amount in the user's account
            TShock.Log.ConsoleInfo($"{user.Name} has {bankAccount.Balance} {usd.DisplayName}");
        }
    }
}
```

#### Taking money from a player
To fetch a bank account from a player, and take money away from them, you can do it like so:

```csharp
using TSEconomy.Configuration.Models;
using TSEconomy.Database.Models;
using TShockAPI;

namespace Examples
{
    public class TakeFromUser
    {
        // we are going to find the TShock user 'johndoe' and take 50 'dollars' away from him
        public void Example()
        {
            // fetch user john doe
            var user = TSEconomy.Helpers.GetUser("johndoe", out var onlinePlayer); // if the user account has an online player, we can utilize it as a TSPlayer, otherwise it is null

            if (user == null) return; // our user account doesn't exist

            // fetch USD
            Currency? usd = Currency.Get("usd"); // we are fetching our currency from it's internal name

            if(usd == null) // log in console if we cant find the currency
            {
                if(onlinePlayer != null)
                {
                    onlinePlayer.SendErrorMessage("'usd' doesn't exist!");
                }

                TShock.Log.ConsoleError("We could not find that currency!");
                return;
            }

            // Fetch our user's bank account
            BankAccount bankAccount = TSEconomy.Api.GetBankAccount(user.ID, usd);

            // try to take money from it
            bool success = bankAccount.TryRemoveBalance(50.0);

            if (success)
            {
                TShock.Log.ConsoleInfo("Success!");
            }
            else
            {
                TShock.Log.ConsoleError("That transaction could not be completed, the player did not have enough money!");
            }


        }
    }
}

```

#### Transferring money from one player to another:
```csharp
using TSEconomy.Database.Models;
using TShockAPI;

namespace Examples
{
    public class TransferToPlayer
    {
        // how do we transfer money from one player to another? john doe -> jane doe
        public void Example(BankAccount johnDoe, BankAccount janeDoe)
        {
            // for this example, since we have already shown how to fetch bank accounts and currencies, we will pass them in through the arguments

            // it's quite simple to make a transaction, for example we will transfer 50 bucks from john doe to jane doe

            johnDoe.TryTransferTo(janeDoe, 50.00); // (-$50) john doe -> jane doe (+$50)

            // we can check to see if the user actually had enough money to make this happen like so:

            bool success = janeDoe.TryTransferTo(johnDoe, 50.00); // (-$50) jane doe -> john doe (+$50)
            if (success)
            {
                TShock.Log.ConsoleInfo("Transaction succeeded!");
            }
            else
            {
                TShock.Log.ConsoleWarn("User did not have enough funds.");
            }
        }
    }
}
```

### Database Table
- **TableName**: `BankAccounts`
- **PrimaryKey**: `ID`

### Properties

- `ID` (int): Unique identifier for the bank account.
- `UserID` (int): Identifier of the user owning the bank account.
- `InternalCurrencyName` (string): Name of the currency used in the bank account.
- `WorldID` (int): Identifier of the world where the bank account exists.
- `Flags` (BankAccountProperties): Properties of the bank account, such as if it's a world account.
- `Balance` (double): Current balance of the bank account. Read-only. **Use methods for adjusting balance, this is to ensure proper transaction logging**

### Methods

#### TryCreateNewAccount
Creates a new bank account.
- **Parameters**: `initialBalance`, `internalCurrencyName`, `userID`, `flags`, `transLog`.
- **Returns**: `BankAccount?`
- **Description**: Attempts to create a new bank account with a specified initial balance, currency, and user.

#### TryAddBalance
Adds a specified amount to the bank account balance.
- **Parameters**: `amount`, `transLog`.
- **Returns**: `bool`
- **Description**: Safely adds an amount to the bank account's balance, updating the database and transaction log.

#### TryRemoveBalance
Removes a specified amount from the bank account balance.
- **Parameters**: `amount`, `transLog`.
- **Returns**: `bool`
- **Description**: Safely deducts an amount from the bank account's balance if funds are sufficient.

#### TryTransferTo (Unimplemented)
Transfers an amount to another bank account.
- **Parameters**: `receiver`.
- **Description**: Placeholder method for future implementation of transferring funds between accounts.

#### SetBalance
Sets the bank account's balance.
- **Parameters**: `amount`, `transLog`.
- **Description**: Directly sets the bank account's balance to a specified amount.

#### TryTransferTo
Transfers an amount to another bank account.
- **Parameters**: `receiver`, `amount`.
- **Returns**: `bool`
- **Description**: Attempts to transfer a specified amount to another bank account.

#### HasPermission
Checks if the user has a specific permission.
- **Parameters**: `perm` (string).
- **Returns**: `bool`
- **Description**: Determines if the user associated with the bank account has a specific permission.

#### HasEnough
Checks if the account has enough balance.
- **Parameters**: `amount` (double).
- **Returns**: `bool`
- **Description**: Checks if the bank account has enough balance to cover a specified amount.

#### AddTransaction
Adds a transaction to the account.
- **Parameters**: `amountChanged`, `transLog`, `flag`.
- **Returns**: `Transaction`
- **Description**: Records a transaction in the bank account.

#### IsWorldAccount
Checks if the account is a world account.
- **Returns**: `bool`
- **Description**: Determines if the bank account is used for the world rather than an individual player.