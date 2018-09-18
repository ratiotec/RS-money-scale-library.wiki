The API is centered on the RsScale class to operate with a money scale device. The class provides the following members:

##### Methods
  - [Open](#open)
  - [Close](#close)
  - [GetCurrencyName](#getcurrencyname)
  - [SetCurrencyName](#setcurrencyname)
  - [GetAccountingValues](#getaccountingvalues)
  - [RemoveDenomination](#removedenomination)
  - [SetDenominationValue](#setdenominationvalue)
  - [SetDenominationWeight](#setdenominationweight)
  - [SetDenomionationText](#setdenomionationtext)
  - [GetWeight](#getweight)
  - [GetFloatValue](#getfloatvalue)
  - [GetFloatStatus](#getfloatstatus)
  - [GetUserId](#getuserid)
  - [SetUserId](#setuserid)
  - [GetProfileName](#getprofilename)
  - [SetProfileName](#setprofilename)

##### Properties
  - [IsConnected](#isconnected)
  - [IsOpen](#isopen)

##### Constants
  - [MaxCurrencies](#maxcurrencies)
  - [MaxDenominationTextLength](#maxdenominationtextlength)
  - [Timeout](#timeout)

***
### Methods
####Open
Opens a connection to a connected money scale device to use accounting operations. The money scale needs to be connected with its mini USB cable and turned into transfer mode. The transfer mode is initiated by press and holding the [+] device key.
##### Asynchronous signatures
```csharp
async Task OpenAsync()
async Task OpenAsync(int timeout)
```
##### Synchronous signatures
```csharp
void Open()
void Open(int timeout)
```
##### Parameters
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns `Task` to indicate weather the operation has finished.
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was a unknown protocol response or a timeout occured.

***
####Close
Closes and open money scale connection. The method is also called by the IDisposable implementation.
##### Asynchronous signatures
```csharp
async Task CloseAsync()
async Task CloseAsync(int timeout)
```
##### Synchronous signatures
```csharp
void Close()
void Close(int timeout)
```
##### Parameters
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns `Task` to indicate weather the operation has finished.
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was a unknown protocol response or a timeout occured.

***
####GetCurrencyName
Gets the currency name as three letter ISO code
##### Asynchronous signatures
```csharp
async Task<string> GetCurrencyNameAsync(int currencyIndex)
async Task<string> GetCurrencyNameAsync(int currencyIndex, int timeout)
```
##### Synchronous signatures
```csharp
string GetCurrencyName(int currencyIndex)
string GetCurrencyName(int currencyIndex, int timeout)
```
##### Parameters
* ***currencyIndex***

  Defines the currency which name will be returned. Current currency = 0, first currency = 1, second currency = 2, third currency = 3.
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns the three letter currency name in ISO code as `Task<string>` (`string`).
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.
* ***ArgumentException***

  Raises if the currency index is out of range

***
####SetCurrencyName
Sets the currency name as three letter ISO code
##### Asynchronous signatures
```csharp
async Task SetCurrencyNameAsync(int currencyIndex, string name)
async Task SetCurrencyNameAsync(int currencyIndex, string name, int timeout)
```
##### Synchronous signatures
```csharp
void SetCurrencyName(int currencyIndex, string name)
void SetCurrencyName(int currencyIndex, string name, int timeout)
```
##### Parameters
* ***currencyIndex***

  Defines the currency which name will be set. Current currency = 0, first currency = 1, second currency = 2, third currency = 3.
* ***name***

  The new currency name.
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns `Task` to indicate weather the operation has finished.
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.
* ***ArgumentException***

  Raises if the currency index is out of range

***
####GetAccountingValues
Gets a list with measured accounting details for each denomination in the given currency.
##### Asynchronous signatures
```csharp
async Task<IList<AccountingItem>> GetAccountingValuesAsync()
async Task<IList<AccountingItem>> GetAccountingValuesAsync(int timeout)
async Task<IList<AccountingItem>> GetAccountingValuesAsync(int currencyIndex, int timeout)
```
##### Synchronous signatures
```csharp
IList<AccountingItem> GetAccountingValues()
IList<AccountingItem> GetAccountingValues(int timeout)
IList<AccountingItem> GetAccountingValues(int currencyIndex, int timeout)
```
##### Parameters
* ***currencyIndex***

  Defines the currency for accounting data. Current currency = 0, first currency = 1, second currency = 2, third currency = 3.
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns a list of `AccountingItem` instances. Each contains the measured denomination value (in lowest currency unit), the quantity, the weight of a single piece and the type of cash (coin, banknote or coin roll). When coin roll feature is enabled the quantities are merged into its corresponding coins. Otherwise coin roll item are seperated (coin roll feature enabled as seperated).
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.
* ***ArgumentException***

  Raises if the currency index is out of range

***
####RemoveDenomination
Removes a denomination from currency.
##### Asynchronous signatures
```csharp
async Task RemoveDenominationAsync(int currencyIndex, int denominationIndex)
async Task RemoveDenominationAsync(int currencyIndex, int denominationIndex, int timeout)
```
##### Synchronous signatures
```csharp
void RemoveDenomination(int currencyIndex, int denominationIndex)
void RemoveDenomination(int currencyIndex, int denominationIndex, int timeout)
```
##### Parameters
* ***currencyIndex***

  Defines the currency. Current currency = 0, first currency = 1, second currency = 2, third currency = 3.
* ***denominationIndex***

  Defines the denomination which will be removed.
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns `Task` to indicate weather the operation has finished.
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.
* ***ArgumentException***

  Raises if the currency index is out of range

***
####SetDenominationValue
Set the value for a denomination.
##### Asynchronous signatures
```csharp
async Task SetDenominationValueAsync(int currencyIndex, int denominationIndex, double newValue)
async Task SetDenominationValueAsync(int currencyIndex, int denominationIndex, double newValue, int timeout)
```
##### Synchronous signatures
```csharp
void SetDenominationValue(int currencyIndex, int denominationIndex, double newValue)
void SetDenominationValue(int currencyIndex, int denominationIndex, double newValue, int timeout)
```
##### Parameters
* ***currencyIndex***

  Defines the currency. Current currency = 0, first currency = 1, second currency = 2, third currency = 3.
* ***denominationIndex***

  Defines the denomination which will be modified.
* ***newValue***

  Defines the new value for the denomination in lowest currency unit.
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns `Task` to indicate weather the operation has finished.
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.
* ***ArgumentException***

  Raises if the currency index is out of range

***
####SetDenominationWeight
Sets the coin or banknote weight for a denomination.
##### Asynchronous signatures
```csharp
async Task SetDenominationWeightAsync(int currencyIndex, int denominationIndex, double newWeight, CashType cashType)
async Task SetDenominationWeightAsync(int currencyIndex, int denominationIndex, double newWeight, CashType cashType, int timeout)
```
##### Synchronous signatures
```csharp
void SetDenominationWeight(int currencyIndex, int denominationIndex, double newWeight, CashType cashType)
void SetDenominationWeight(int currencyIndex, int denominationIndex, double newWeight, CashType cashType, int timeout)
```
##### Parameters
* ***currencyIndex***

  Defines the currency. Current currency = 0, first currency = 1, second currency = 2, third currency = 3.
* ***denominationIndex***

  Defines the denomination which will be modified.
* ***newWeight***

  The new weight (in gramm) for the denomination.
* ***cashType***

  The type of cash as coin or banknote.
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns `Task` to indicate weather the operation has finished.
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.
* ***ArgumentException***

  Raises if the currency index is out of range

***
####SetDenomionationText
Sets a eight letter denomination text (only on RS 2000 devices with version 17.09.15 or greater). Longer string will be trimmed.
##### Asynchronous signatures
```csharp
async Task SetDenomionationTextAsync(int currencyIndex, int denominationIndex, string text)
async Task SetDenomionationTextAsync(int currencyIndex, int denominationIndex, string text, int timeout)
```
##### Synchronous signatures
```csharp
void SetDenomionationText(int currencyIndex, int denominationIndex, string text)
void SetDenomionationText(int currencyIndex, int denominationIndex, string text, int timeout)
```
##### Parameters
* ***currencyIndex***

  Defines the currency. Current currency = 0, first currency = 1, second currency = 2, third currency = 3.
* ***denominationIndex***

  Defines the denomination which will be modified.
* ***text***

  Defines the new text label. String longer then eight characters will be trimmed. The characters A-Z are supported only.
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns `Task` to indicate weather the operation has finished.
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.
* ***ArgumentException***

  Raises if the currency index is out of range

***
####GetWeight
Gets the raw measured weight in gramm.
##### Asynchronous signatures
```csharp
async Task<double> GetWeightAsync()
async Task<double> GetWeightAsync(int timeout)
```
##### Synchronous signatures
```csharp
double GetWeight()
double GetWeight(int timeout)
```
##### Parameters
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns the raw weight in gramm as `Task<double>` (`double`).
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.
* ***ArgumentException***

  Raises if the currency index is out of range

***
####GetFloatValue
Gets the user-defined float value.
##### Asynchronous signatures
```csharp
async Task<int> GetFloatValueAsync()
async Task<int> GetFloatValueAsync(int timeout)
```
##### Synchronous signatures
```csharp
int GetFloatValue()
int GetFloatValue(int timeout)
```
##### Parameters
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns the user-defined float value in lowest currency unit as `Task<int>` (`int`).
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.
* ***ArgumentException***

  Raises if the currency index is out of range

***
####GetFloatStatus
Gets the indication if user-defined float is active.
##### Asynchronous signatures
```csharp
async Task<bool> GetFloatStatusAsync()
async Task<bool> GetFloatStatusAsync(int timeout)
```
##### Synchronous signatures
```csharp
bool GetFloatStatus()
bool GetFloatStatus(int timeout)
```
##### Parameters
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns the float status as `Task<bool>` (`bool`).
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.
* ***ArgumentException***

  Raises if the currency index is out of range

***
####GetUserId
Gets the current user id (RS 2000 devices only)
##### Asynchronous signatures
```csharp
async Task<int> GetUserIdAsync()
async Task<int> GetUserIdAsync(int timeout)
```
##### Synchronous signatures
```csharp
bool GetUserId()
bool GetUserId(int timeout)
```
##### Parameters
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns the current user id as `Task<int>` (`int`).
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.

***
####SetUserId
Sets the current user id. The device will be reseted to user 0 if a parameter was given outside valid range. (RS 2000 devices only)
##### Asynchronous signatures
```csharp
async Task SetUserIdAsync(int userId)
async Task SetUserIdAsync(int userId, int timeout)
```
##### Synchronous signatures
```csharp
void SetUserId(int userId)
void SetUserId(int userId)
```
##### Parameters
* ***userId***

  The new user id.

* ***timeout***

  Sets a timeout in milliseconds.

##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.

***
####GetProfileName
Gets the profile name (RS 2000 devices only)
##### Asynchronous signatures
```csharp
async Task<char> GetProfileNameAsync()
async Task<char> GetProfileNameAsync(int timeout)
```
##### Synchronous signatures
```csharp
bool GetProfileName()
bool GetProfileName(int timeout)
```
##### Parameters
* ***timeout***

  Sets a timeout in milliseconds.

##### Return
The method returns the current profile as `Task<char>` (`char`).
##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.

***
####SetProfileName
Sets the profile name (RS 2000 devices only)
##### Asynchronous signatures
```csharp
async Task SetProfileNameAsync(char name)
async Task SetProfileNameAsync(char name, int timeout)
```
##### Synchronous signatures
```csharp
bool SetProfileName(char name)
bool SetProfileName(char name, int timeout)
```
##### Parameters
* ***name***

  Profile name character

* ***timeout***

  Sets a timeout in milliseconds.

##### Exceptions
* ***InvalidOperationException***

  Raises if the there was no connected or opened money scale. The exception is also thrown when a timeout occured.

***
### Properties
####IsConnected
Indicates if a money scale is connected by USB.
##### Signature
```csharp
bool IsConnected { get; }
```

***
####IsOpen
Indicates if a money scale connection is opened 
##### Signature
```csharp
bool IsOpen { get; }
```

***
### Constants
####MaxCurrencies
Defines the amount of installed currencies.
##### Signature
```csharp
int MaxCurrencies = 3;
```

***
####MaxDenominationTextLength
Defines the max. text length for a denomination text.
##### Signature
```csharp
int MaxDenominationTextLength = 8;
```

***
####Timeout
Defines the default timeout for overloaded methods without timeout parameter.
##### Signature
```csharp
int Timeout = 10000;
```