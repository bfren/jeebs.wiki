# Jeebs

Welcome to Jeebs, a framework enabling Rapid Application Development.  Use the sidebar to navigate the documentation (still under construction) for the sub-packages.  The primary ones are [Jeebs.Apps.WebApps](Jeebs.Apps.WebApps), [Jeebs.Data](Jeebs.Data), [Jeebs.Result](Jeebs.Result), and [Jeebs.WordPress](Jeebs.WordPress).

## DateRange

Using an `IRange<T>` interface (inspired by [Martin Fowler](https://martinfowler.com/eaaDev/Range.html)) this represents a range of dates, to help you determine if a date lies within that range, or another range overlaps that range.

```csharp
var from = new DateTime(2020, 7, 1);
var to = new DateTime(2020, 7, 31);
var range = new DateRange(from, to);

range.Includes(new DateTime(2020, 7, 18)); // returns true
range.Includes(new DateTime(2020, 8, 18)); // returns false
```

There is also a `Length` property which tells you the number of days in this range.

And if `from` is *after* `to`, you will get an `ArgumentException`.  There are a couple of static methods if you aren't interested in the start or end of your range:

```csharp
var date = new DateTime(2020, 6, 25);
var upTo = DateRange.UpTo(date); // range is from DateTime.MinValue to date
var from = DateRange.From(date); // range is from date to DateTime.MaxValue
```

## DateTimeInt

At first this is probably a slightly random concept - encoding a date as a number sounds a bit Excel - but bear with me.  I was writing a project where certain parts of the date of an event were known - for example, the year and month - but not the rest - the day or time.  I needed to store that information in a database but didn't want to use five columns for it, and I wanted to be able to sort by that field so rows - even with some missing data - would be in vaguely the right place.

So I came up with `DateTimeInt`.  The encoded date is in the format `yyyymmddHHMM` (I decided adding seconds was a step too far!) and should normally be stored as a string (in case the year is 0000) rather than a number.  (You can create a `DateTimeInt` from a `long` but the first thing it does is convert it `ToString("000000000000")` so you may as well start with the string...).

```csharp
var dateTimeInt = new DateTimeInt(2020, 6, 0, 12, 0);
dateTimeInt.ToString(); // 202006001200 - date and minute are zero

var dateTimeInt = new DateTimeInt(new DateTime(2020, 7, 12));
dateTimeInt.ToString(); // 202007120000 - hour and minute are zero

var dateTimeInt = new DateTimeInt("000010001530"); // I suggest using 24-hour time to avoid ambiguity
dateTimeInt.Year; // 0
dateTimeInt.Month; // 10
dateTimeInt.Day; // 0
dateTimeInt.Hour; // 15
dateTimeInt.Minute; // 30
dateTimeInt.ToLong(); // 10001530

var dateTimeInt = new DateTimeInt("000"); // ArgumentException
var dateTimeInt = new DateTimeInt("foo"); // ArgumentException

var dateTimeInt = new DateTimeInt("000010320000"); // won't fail as in correct format
dateTimeInt.IsValidDateTime(); // returns false - there are not 32 days in October

var dateTimeInt = new DateTimeInt("000015150000"); // won't fail as in correct format
dateTimeInt.IsValidDateTime(); // returns false - there are not 15 months in a year
```

`IsValidDateTime()` is clever enough to check that the number of days in the month is correct - the only thing it doesn't (yet) support is Leap Year detection, so you could have a 29 February in 2019 (for example).

You can set the properties to whatever you like (e.g. `dateTimeInt.Year = 34205`) but `ToString()` and `ToLong()` will fail because only four-digit dates are supported.

## Enumerated & EnumeratedList

`Enumerated` was written when I was writing my [WordPress](WordPress) wrapper library.  I wanted to be able to represent and persist string enumerations.  If C# supported Discriminated Unions like F# this would be a whole lot easier...

Here is (some of) the code from [Taxonomy.cs](https://bcgit.uk/jeebs/v4/-/blob/main/Libraries/Jeebs.WordPress.Entities/Enums/Taxonomy.cs):

```csharp
public sealed class Taxonomy : Enumerated
{
    public Taxonomy(string name) : base(name) { }

    public static readonly Taxonomy Blank = new Taxonomy("");
    public static readonly Taxonomy PostCategory = new Taxonomy("category");
    public static readonly Taxonomy PostTag = new Taxonomy("post_tag");
    public static readonly Taxonomy LinkCategory = new Taxonomy("link_category");
    public static readonly Taxonomy NavMenu = new Taxonomy("nav_menu");

    private static readonly HashSet<Taxonomy> all;

    static Taxonomy()
        => all = new HashSet<Taxonomy>(new[] { PostCategory, PostTag, LinkCategory, NavMenu });

    public static bool AddCustomTaxonomy(Taxonomy taxonomy)
        => all.Add(taxonomy);

    public static Taxonomy Parse(string name)
        => Parse(name, all.ToArray()).Unwrap(() => Blank);

    public static bool IsRegistered(Taxonomy taxonomy)
        => IsRegistered(taxonomy.ToString(), all.ToArray());
}
```

The abstract class `Enumerated` requires a `name` value in its constructor: this would be the enumerated value.  In the above example you can see the five default values for a taxonomy in the WordPress database.  They are added to a private  `HashSet<Taxonomy>` field.

First you will note that the `Enumerated` class is extensible: `AddCustomTaxonomy()` enables you to add additional enumerated values outside the default class.  For the WordPress wrapper this is a critical feature, as adding custom taxonomies is one of the basic principles of extending WordPress.

Second you will see the `Parse(string name)` method.  This enables you to take a string and attempt to parse it into an enumerated value.  The base method returns an `Option<T>` - another feature inspired by F#, [see here](Option) - so you'll never receive a null or an exception.  Here the `Option<T>` is 'unwrapped' with a default value of `Blank`.  The implementation of `Parse()` in the base class uses a thread-safe cache to speed up the parsing.

```csharp
public class PostModel
{
    public long Id { get; set; }
    public Taxonomy Tax { get; set; }
}

var post = new PostModel { Id = 1; Tax = Taxonomy.Category; };

var taxonomy = Taxonomy.Parse("post_tag"); // returns Some<Taxonomy> where the Value property is Taxonomy.PostTag
var taxonomy = Taxonomy.Parse("invalid"); // returns None<Taxonomy>
```

Where this comes into its own is in serialising and deserialising values for a data connection.  `EnumeratedList` helps with this by providing two methods: `Serialise()` and `Deserialise(string json)`.  They convert the enumerated values to strings and back.

## MimeType

## Option

The concepts and usage of this class is so important it has [its own section](Option).

## PagedList & PagingValues

## Version