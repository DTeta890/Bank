# Banking System Console Application - Assignment

## Overview
Create a console-based banking application in C# that allows users to manage multiple bank accounts, perform transactions, and view transaction history.

## Learning Objectives
- Practice object-oriented programming principles
- Work with Lists and collections
- Implement data models with proper encapsulation
- Create menu-driven console applications
- Handle user input validation
- Work with DateTime and transaction tracking

## Project Structure
Your project should have the following structure:
```
Bank/
├── Program.cs
└── Data/
    ├── Account.cs
    └── Transaction.cs
```

## Requirements

### Part 1: Transaction Class (`Data/Transaction.cs`)
Create a `Transaction` class with the following specifications:

**Properties:**
- `Id` (int) - Primary key
- `Amount` (int) - Transaction amount (positive for deposits, negative for withdrawals)
- `Date` (DateTime) - Date and time of the transaction
- `AccountId` (int) - Foreign key reference to Account
- `Account` (virtual Account) - Navigation property to Account

**Constructor:**
- Accept `amount` and `date` as parameters
- Initialize the Amount and Date properties

**Attributes:**
- Use `[Key]` attribute for Id
- Use `[ForeignKey("AccountId")]` attribute for Account property

### Part 2: Account Class (`Data/Account.cs`)
Create an `Account` class with the following specifications:

**Properties:**
- `Id` (int) - Primary key with [Key] attribute
- `Owner` (string) - Account owner's full name
- `Iban` (string) - Auto-generated IBAN number
- `Balance` (int, read-only) - Calculated property that sums all transactions
- `Transactions` (virtual List<Transaction>) - List of all transactions

**Static Fields:**
- `Seed` (private static int) - Starting at 100, used to generate unique IBAN numbers

**Constructor:**
- Accept `owner` name as parameter
- Set the Owner property
- Generate IBAN by incrementing Seed and formatting as "IBAN{Seed}"
- Initialize empty Transactions list
- Create initial transaction with amount 0 and current DateTime
- Add initial transaction to the list

**Methods:**

1. `MakeDeposit(int amount)`
   - Validate that amount is greater than 0
   - If valid:
     - Create new Transaction with positive amount
     - Add to Transactions list
     - Display success message with new balance
   - If invalid: Display error message

2. `MakeWithdraw(int amount)`
   - Validate that amount is positive and does not exceed balance
   - If valid:
     - Create new Transaction with negative amount
     - Add to Transactions list
     - Display success message with new balance
   - If invalid: Display error message

3. `ShowHistory()`
   - Display formatted table with columns: Nr, Amount, Date
   - Loop through all transactions with index
   - Mark the first transaction as "Account Created!"
   - Use StringBuilder for efficient string concatenation

### Part 3: Main Program (`Program.cs`)
Create the main program with the following specifications:

**Static Fields:**
- `Accounts` (private static List<Account>) - List to store all accounts

**Main Menu Loop:**
Display the following menu options:
```
1) Create Account
2) List Accounts
3) Select Account
0) Exit
```

**Menu Option 1 - Create Account:**
- Prompt for owner's full name
- Create new Account object
- Add to Accounts list
- Display confirmation with owner name and IBAN
- Wait for user to press Enter

**Menu Option 2 - List Accounts:**
- Call `DisplayUsers()` method
- Wait for user to press Enter

**Menu Option 3 - Select Account:**
- Call `DisplayUsers()` to show available accounts
- Prompt user to enter account number (1-based index)
- Validate the account number exists
- If valid, show account submenu (see below)
- If invalid, display error message

**Account Submenu:**
Display selected account information:
```
Account under the name of {Owner}
IBAN: {Iban}    Balance: ${Balance}

1) Make Deposit
2) Make Withdraw
3) Show Account History
0) Exit
```

**Submenu Options:**
1. **Make Deposit:**
   - Prompt for amount
   - Validate input is a valid integer
   - Call `MakeDeposit()` method
   - Wait for user to press Enter

2. **Make Withdraw:**
   - Prompt for amount
   - Validate input is a valid integer
   - Call `MakeWithdraw()` method
   - Wait for user to press Enter

3. **Show Account History:**
   - Call `ShowHistory()` method
   - Wait for user to press Enter

**Helper Method:**
`DisplayUsers()` - Static method that:
- Creates a formatted table with columns: Nr, Owner, IBAN, Balance, Date Created
- Uses StringBuilder for efficiency
- Iterates through Accounts list with 1-based indexing
- Extracts Date Created from the first transaction
- Displays the formatted table

## Technical Requirements

### Input Validation
- All user inputs must be validated using `int.TryParse()`
- Invalid inputs should display error message and not crash the program
- Menu loops should continue until valid input or exit option chosen

### User Experience
- Use `Console.Clear()` to keep interface clean
- Display appropriate success/error messages
- Use `Console.ReadLine()` to pause after operations
- Format output using tabs (`\t`) and newlines (`\n`)

### Code Quality
- Use proper naming conventions (PascalCase for classes, camelCase for variables)
- Include proper namespaces
- Use appropriate access modifiers (public, private, static)
- Use StringBuilder for building multi-line strings
- Follow object-oriented principles

## Testing Checklist
Test your application with the following scenarios:

- [ ] Create multiple accounts with different owner names
- [ ] List all accounts and verify information is correct
- [ ] Select an account and view its details
- [ ] Make deposits with valid amounts
- [ ] Make deposits with invalid amounts (0, negative)
- [ ] Make withdrawals with valid amounts
- [ ] Attempt to withdraw more than balance
- [ ] Attempt to withdraw negative amounts
- [ ] View transaction history after multiple transactions
- [ ] Verify balance calculation is correct
- [ ] Test invalid menu selections
- [ ] Test non-numeric input for menu choices
- [ ] Test non-numeric input for amounts
- [ ] Verify IBAN numbers are unique for each account
- [ ] Verify Date Created displays correctly
- [ ] Test selecting non-existent account numbers

## Bonus Challenges (Optional)
If you finish early, try these enhancements:

1. Change `int` amounts to `decimal` for cents support
2. Add account search by owner name
3. Add minimum balance requirement
4. Add transaction types (deposit/withdrawal labels)
5. Add data persistence using file I/O
6. Add transfer money between accounts feature
7. Add account deletion with confirmation
8. Implement better error handling with try-catch blocks
9. Add colored console output for success/error messages
10. Add account statement export feature

## Submission Guidelines
Submit your complete solution including:
- All source code files (Program.cs, Account.cs, Transaction.cs)
- Project file (.csproj) and solution file (.sln)
- Screenshot or video demo showing all features working

## Grading Rubric

| Criteria | Points |
|----------|--------|
| Transaction class implementation | 15 |
| Account class implementation | 25 |
| Main menu functionality | 15 |
| Account submenu functionality | 15 |
| Input validation | 10 |
| DisplayUsers method | 10 |
| Code quality and organization | 5 |
| Testing completeness | 5 |
| **Total** | **100** |

## Hints

### Hint 1: Balance Calculation
The Balance property should be a calculated property (no setter). Loop through all transactions and sum their amounts.

### Hint 2: Transaction Amounts
Deposits are stored as positive amounts, withdrawals as negative amounts. This makes balance calculation simple.

### Hint 3: First Transaction
Every account starts with a transaction of amount 0 to mark when it was created.

### Hint 4: 1-Based Indexing
When displaying accounts to users, use 1-based numbering, but remember List uses 0-based indexing.

### Hint 5: StringBuilder Usage
```csharp
var sb = new StringBuilder();
sb.AppendLine("Header");
sb.AppendLine($"Data: {value}");
Console.WriteLine(sb);
```

## Common Mistakes to Avoid
- Forgetting to validate user input
- Not clearing the console between screens
- Using 0-based indexing when displaying to users
- Forgetting to increment the Seed for IBAN generation
- Not handling the case when Transactions list is empty
- Allowing negative deposit amounts
- Allowing withdrawals that exceed balance

## Resources
- [C# Lists Documentation](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)
- [StringBuilder Class](https://docs.microsoft.com/en-us/dotnet/api/system.text.stringbuilder)
- [DateTime Structure](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)
- [Console Class](https://docs.microsoft.com/en-us/dotnet/api/system.console)

Good luck with your implementation!
