#### Supported languages

Currently we support `en` (_English_) and `ru` (_Russian_) languages.

#### Methods

* `Query "name"` return query value from request
* `QueryIs "name" "value"` return true if query have given value
* `Header "name"` return header value from request
* `HeaderIs "name" "value"` return true if header have given value
* `Brand "lang"` generates brand name
* `Character "lang"` generates random character in the given language
* `Characters "lang"` generates from 1 to 5 characters in the given language
* `CharactersN "lang" num` generates n random characters in the given language
* `City "lang"` generates random city
* `Color "lang"` generates color name
* `Company "lang"` generates company name
* `Continent "lang"` generates random continent
* `Country "lang"` generates random country
* `CreditCardNum "vendor"` generated credit card number according to the card number rules
* `CreditCardType` returns one of the following credit values: VISA, MasterCard, American Express and Discover
* `Currency "lang"` generates currency name
* `CurrencyCode` generates currency code
* `Day` generates day of the month
* `Digits "lang"` returns from 1 to 5 digits as a string
* `DigitsN "lang" num` returns n digits as a string
* `DomainName` generates random domain name
* `DomainZone` generates random domain zone
* `EmailAddress` generates email address
* `EmailBody "lang"` generates random email body
* `EmailSubject "lang"` generates random email subject
* `FemaleFirstName "lang"` generates female first name
* `FemaleFullName "lang"` generates female full name it can occasionally include prefix or suffix
* `FemaleFullNameWithPrefix "lang"` generates prefixed female full name if prefixes for the given language are available
* `FemaleFullNameWithSuffix "lang"` generates suffixed female full name if suffixes for the given language are available
* `FemaleLastName "lang"` generates female last name
* `FemalePatronymic "lang"` generates female patronymic
* `FirstName "lang"` generates first name
* `FullName "lang"` generates full name it can occasionally include prefix or suffix
* `FullNameWithPrefix "lang"` generates prefixed full name if prefixes for the given language are available
* `FullNameWithSuffix "lang"` generates suffixed full name if suffixes for the given language are available
* `Gender "lang"` generates random gender
* `GenderAbbrev "lang"` returns first downcased letter of the random gender
* `HexColor` generates hex color name
* `HexColorShort` generates short hex color name
* `IPv4` generates IPv4 address
* `Industry "lang"` generates industry name
* `JobTitle "lang"` generates job title
* `Language "lang"` generates random human language
* `LastName "lang"` generates last name
* `LatitudeDegress` generates latitude degrees (_from -180 to 180_)
* `LatitudeDirection "lang"` generates latitude direction (_N(orth) o S(outh)_)
* `LatitudeMinutes` generates latitude minutes (_from 0 to 60_)
* `LatitudeSeconds` generates latitude seconds (_from 0 to 60_)
* `Latitute` generates latitude
* `Longitude` generates longitude
* `LongitudeDegrees` generates longitude degrees (_from -180 to 180_)
* `LongitudeDirection "lang"` generates (_W(est) or E(ast)_)
* `LongitudeMinutes` generates (_from 0 to 60_)
* `LongitudeSeconds` generates (_from 0 to 60_)
* `MaleFirstName "lang"` generates male first name
* `MaleFullName "lang"` generates male full name it can occasionally include prefix or suffix
* `MaleFullNameWithPrefix "lang"` generates prefixed male full name if prefixes for the given language are available
* `MaleFullNameWithSuffix "lang"` generates suffixed male full name if suffixes for the given language are available
* `MaleLastName "lang"` generates male last name
* `MalePatronymic "lang"` generates male patronymic
* `Model "lang"` generates model name that consists of letters and digits, optionally with a hyphen between them
* `Month "lang"` generates month name
* `MonthNum "lang"` generates month number (_from 1 to 12_)
* `MonthShort "lang"` generates abbreviated month name
* `Paragraph "lang"` generates paragraph
* `Paragraphs "lang"` generates from 1 to 5 paragraphs
* `ParagraphsN "lang" num` generates n paragraphs
* `Password atLeast, atMost, allowUpper, allowNumeric, allowSpecial` generates password with the length from atLeast to atMOst charachers, allow parameters specify whether corresponding symbols can be used
* `Patronymic "lang"` generates patronymic
* `Phone "lang"` generates random phone number using one of the formats format specified in phone_format file
* `Product "lang"` generates product title as brand + product name
* `ProductName "lang"` generates product name
* `Sentence "lang"` generates random sentence
* `Sentences "lang"` generates from 1 to 5 random sentences
* `SentencesN "lang" num` generates n random sentences
* `SimplePassword` is a wrapper around Password, it generates password with the length from 6 to 12 symbols, with upper characters and numeric symbols allowed
* `State "lang"` generates random state
* `StateAbbrev "lang"` generates random state abbreviation
* `Street "lang"` generates random street name
* `StreetAddress "lang"` generates random street name along with building number
* `Title "lang"` generates from 2 to 5 titleized words
* `TopLevelDomain` generates random top level domain
* `UserName "lang"` generates user name in one of the following forms first name + last name, letter + last names or concatenation of from 1 to 3 lowercased words
* `WeekDay "lang"` generates name ot the week day
* `WeekDayShort "lang"` generates abbreviated name of the week day
* `WeekdayNum "lang"` generates number of the day of the week
* `Word "lang"` generates random word
* `Words"lang"` generates from 1 to 5 random words
* `WordsN "lang" num` generates n random words
* `Year from, to` generates year using the given boundaries
* `Zip` generates random zip code using one of the formats specifies in zip_format file