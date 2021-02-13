## Why?

Inspired by learning F#, the Result project is centred around the monad `IR<T>`, which is an interface representing the result of an action.  There are many advantages to this approach:

- A more functional programming model is possible: instead of large methods, operations can be split into functions returning `IR<T>`
- Null is never a problem
- With disciplined use, uncaught exceptions can be a thing of the past
- [Result chaining](Jeebs.Result.Chain) is possible

`IR<T>` can be in one of three variants:

- `IOk<T>`: the action executed successfully
- `IOkV<T>`: the action executed successfully and returns a value of type `T`
- `IError<T>`: the action did not execute successfully

None of these are created directly, but via the `Result` static class, e.g.

- `Result.Ok<T>()` returns an `IOk<T>`
- `Result.OkV<T>(T value)` returns an `IOkV<T>` with a `T Value` property
- `Result.Error<T>()` returns an `IError<T>`

..and so on - I suggest you check out the source for the full list [Result.cs](https://github.com/bencgreen/jeebs/blob/main/Libraries/Jeebs.Result/Result.cs).

## Usage

Consider the following library method:

```csharp
public int CountCustomers()
{
    // connect to database
    // run query
    // return count
}
```

What happens if there is a problem?  Will it throw an exception or catch it?  If it catches it, how will it let the calling method know something has gone wrong?  Does `0` mean it went wrong, or there are really no customers?

What about the following:

```csharp
public IR<int> CountCustomers() =>
    connectToDatabase() switch
    {
        IDbConnection db => 
            runQuery(db) switch
            {
                List<Customer> customers =>
                    Result.OkV(customers.Count),

                _ =>
                    Result.Error<int>().AddMsg().OfType<ErrorRunningCountQueryMsg>()
            },

        _ =>
            Result.Error<int>().AddMsg().OfType<ErrorConnectingToDatabaseMsg>();
    }
```

Here we get either an `IOkV<int>` where the `Value` property is the number of customers, or an `IError<int>` where the `Messages` property contains an error message helpfully telling you what went wrong.

But what if there is an exception in `connectToDatabase()` or `runQuery()`?  Surely this only pushes the problem somewhere else?  Of course - which is why to use the framework best, `connectToDatabase()` and `runQuery()` *also* need to return `IR<T>`.

## Enabling LINQ Support

(If you don't want to know how it works, skip ahead to the next section!)

One of the things that makes working with `IR<T>` significantly easier is LINQ support.  The following code comes from [RExtensions_SelectMany.cs](https://github.com/bencgreen/jeebs/blob/main/Libraries/Jeebs.Result/Extensions/RExtensions_SelectMany.cs).

```csharp
public static IR<V> SelectMany<T, U, V>(this IR<T> @this, Func<T, IR<U>> bind, Func<T, U, V> map) =>
    @this switch
    {
        IOkV<T> t => 
            bind(t.Value) switch
            {
                IOkV<U> u =>
                    map(t.Value, u.Value) switch
                    {
                        V v => 
                            u.OkV(v),

                        _ =>
                            u.Error<V>()
                    },

                { } e => 
                    e.Error<V>()
            },

        { } => 
            e.Error<V>()
    };
```

You will come across `Bind` and `Map` frequently in functional programming - they handle 'lifting' ordinary objects into the world of a monad.  (Monads aren't that scary, you use one all the time because `IEnumerable<T>` is a monad!  Think of them as wrappers.)

What happens in `SeletMany()` is this:

- the original input (`this IR<T> @this`) is tested
- if it is an `IOkV<T>`, the inner value - `(T) t.Value` - is passed to the `bind` function which returns an `IR<U>`
- if that is an `IOkV<U>`, the inner value - `(U) u.Value` - is passed (with `t.Value`) to the `map` function which returns `V v`
- if that is not null, the value - `(V) v` - is then 'lifted' by `y.OkV(v)` which returns `IOkV<V>` with a `Value` of `v`
- if any of that fails, an error of the *final* return type `V` is returned

We use the actual result objects to return an `IError<V>` (instead of using the `Result.Error<V>()` static method) because that way we retain any messages that have been added to the `Messages` store up to this point.

Other extension methods (`Select()` and `Where()`) are also available for use in LINQ queries.

All that may mean absolutely nothing to you... but hopefully the next section will be more helpful!

## Using LINQ

Going back to our previous example, what we really want are for the signatures of `connectToDatabase()` and `runQuery()` to look like this:

```csharp
public IR<IDbConnection> connectToDatabase() { }
public IR<int> runQuery(IDbConnection db) { }
```

We can now trust those two methods to catch any exceptions and return helpful messages for us to use, and rewrite our original method like so:

```csharp
public IR<int> CountCustomers()
{
    return from db in connectToDatabase()
           from customers in runQuery(db)
           select customers.Count;
}
```

Even if `connectToDatabase()` returns an `IError<IDbConnection>`, **it is converted by `SelectMany()` into an `IError<int>`**.  Whether you have two or twenty different `from x in y`, you will *always* get an `IR<T>` of whatever type your `select` clause takes.

And, if `connectToDatabase()` or `runQuery()` fails, **the query will never run `select customers.Count`** so you can rely on `customers` *never* being `null`.

So we could, if you wanted, do something like this:

```csharp
public IR<string> CountCustomers()
{
    return from db in connectToDatabase()
           from customers in runQuery(db)
           where customers.Count > 0
           select customers.Count.ToString();
}
```

Now, if your list of customers has more than one customer in it, you will receive a string version of the number; otherwise you will receive an `IError<string>`.

This simple chaining can be used infinitely, provided each of the following returns `IR<T>`:

```csharp
public IR<OrderPlaced> PlaceOrder(long customerId, Order order)
{
    return from db in connectToDatabase()
           from customer in getCustomer(db, customerId)
           from orderId in insertOrder(db, order)
           from orderInfo in getOrderInfo(db, orderId)
           from emailSent in sendConfirmationEmail(customer, orderInfo)
           select new OrderPlaced
           {
               Customer = customer,
               OrderInfo = orderInfo,
               EmailSent = emailSent
           };
}
```

Whatever happens, wherever an error occurs, you will *always* receive back an `IR<OrderPlaced>`.  You can either than use `PlaceOrder` in *another* chain, or ultimately check the result like so:

```csharp
var placed = PlaceOrder(customerId, order);
if (placed is IOkV<OrderPlaced> ok)
{
    // do something positive
}
else
{
    // placed.Messages contains information about whatever went wrong
}
```

Of course, for the bubbling of errors and messages to work, each of those functions must catch any exceptions and return an error result with a helpful message - otherwise you'll still get exceptions, or you'll get an error but won't know why!

## Writing Functions

Earlier we saw the `.AddMsg()` extension method.  This is how we provide information to the calling function about something that has gone wrong (or right - you can use this for auditing success every much as failure).  Each message must implement the empty `IMsg` interface - or, for catching exceptions, the `IExceptionMsg` interface (or the `Jm.ExceptionMsg` abstract class).

So, if we were to implement the `sendConfirmationEmail()` function above, what sorts of things might go wrong?

```csharp
public class CustomerHasNoEmailAddressMsg : IMsg { }
public class SmtpClientNotConfiguredMsg : IMsg { }
public class SendingConfirmationEmailExceptionMsg : Jm.ExceptionMsg
{
    public SendingConfirmationEmailExceptionMsg(Exception ex) : base(ex) { }
}
```

There could be all sorts of other things that go wrong, but that's enough for starters.  With those message classes written, here is what our `sendConfirmationEmail()` function might look like:

```csharp
public IR<bool> sendConfirmationEmail(Customer customer, OrderInfo orderInfo)
{
    // check customer email address
    if (customer.EmailAddress is null)
    {
        return Result.OkV(false).AddMsg().OfType<CustomerHasNoEmailAddressMsg>();
    }

    // build confirmation email
    var email = new Email(customer, orderInfo);

    // get SMTP client and check it is configured
    var smtpClient = getSmtpClient();
    if (!smtpClient.Valid)
    {
        return Result.OkV(false).AddMsg().OfType<SmtpClientNotConfiguredMsg>();
    }

    // attempt to send the email
    try
    {
        smtpClient.Send(email);
        return Result.OkV(true);
    }
    catch (Exception ex)
    {
        return Result.OkV(false).AddMsg(new SendingConfirmationEmailExceptionMsg(ex));
    }
}
```

(Of course, sending an email is where we would really want to use an asynchronous model.  For this we need the [result chain](Jeebs.Result.Chain) project.)

The key part is `Result.OkV()`.  For the LINQ syntax to work you **must** return a **value**, not just an 'Ok'.  If we had done `Result.Ok<bool>()`, the `SelectMany()` function would turn that into an `IError<bool>` - check out the `switch` statements: anything other than an `IOkV<T>` match will return an `IError<T>`.

You will also notice that we don't return `Result.Error<bool>()` even when something goes wrong, but `Result.OkV(false)`.  Why?  Because we don't want to break the chain.  If something goes wrong in `connectToDatabase()` we *definitely* want to break the chain, so we would return `Result.Error<IDbConnection>()`.  It's a bit like a short-circuit: as soon as an `IError` is returned, the rest of the functions are bypassed.

But, if a *confirmation email* doesn't get sent - is that *really* so bad?  We want to *know* it didn't get sent, sure - but there's no reason to break the chain (in this example).

## Messages with Values

If we wanted to make our `sendConfirmationEmail()` function even more useful, we might change `CustomerHasNoEmailAddressMsg` to implement `WithValueMsg<T>`:

```csharp
public class CustomerHasNoEmailAddressMsg : Jm.WithValueMsg<int>
{
    private readonly int customerId;

    public CustomerHasNoEmailAddressMsg(int customerId) =>
        this.customerId = customerId;

    public override string ToString() =>
        $"Customer {customerId} does not have a valid email address.";
}
```