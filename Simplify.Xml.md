# Simplify.Xml Documentation

	Provides XML extension functions and `XmlSerializator`.

> Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.Xml/) or [source package](https://www.nuget.org/packages/Simplify.Xml.Sources/)

## XML extensions

```csharp
// Gets the outer XML string of an XElement (inner XML and itself).
public static string OuterXml(this XElement element);

// Gets the inner XML string of an XElement.
public static string InnerXml(this XElement element);
```

## XML serializer (XmlSerializator)

```csharp
// Serializes the specified items list to a XML string.
public static string Serialize<T>(IList<T> items);

// Serialize object to XElement.
public static XElement ToXElement<T>(T obj);

// Deserialize XElement to object.
public static T FromXElement<T>(XElement xElement);
```