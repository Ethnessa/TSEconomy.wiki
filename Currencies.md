## Currencies in TSEconomy

### Overview
TSEconomy introduces a unique approach to handling currencies, distinct from the SEconomy model. Our system eschews the quadrant system in favor of a more flexible design, allowing for the creation of an unlimited number of currencies. This innovative feature sets the stage for future developments, including the ability for these currencies to be exchangeable with configurable exchange rates.

### Configuration
Currency configuration in TSEconomy is managed through the `TSEconomy.json` file, specifically within the `Currencies` array. This array comprises various `Currency` objects, each representing a distinct currency with customizable attributes.

#### Currency Object
As of [Pre Release 11](https://github.com/Average-Org/TSEconomy/releases/tag/preview-11), the structure of a `Currency` object is as follows:

```json
{
  "DisplayName": "Dollar",
  "InternalName": "usd",
  "Symbol": "$"
}
```

#### Attributes Explained
- **DisplayName**: This is the name of the currency as it appears in-game, providing a user-friendly identification.
- **InternalName**: Serving as a unique identifier, this name is used internally in the code and within the database. It's crucial to ensure that each `InternalName` is distinct to avoid conflicts.
- **Symbol**: The symbol represents the visual shorthand or glyph for the currency, such as "$" for Dollar.

### Important Note
While configuring your currencies, it's essential to ensure that the `InternalName` for each currency is unique. This uniqueness is vital for maintaining the integrity of the database and the internal logic of TSEconomy.
