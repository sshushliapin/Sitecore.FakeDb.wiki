> **Important:**

> If you are running Sitecore 7.5 or higher, consider using `Sitecore.Abstractions.ITranslate` interface from the `Sitecore.Abstractions` assembly.

FakeDb supports a simple localization mechanism. You can call the Translate.Text() or
Translate.TextByLanguage() method to get a 'translated' version of the original text.
The translated version gets the language name added to the initial phrase.

``` csharp
[Fact]
public void HowToUnitTestLocalization()
{
  // init languages
  Sitecore.Globalization.Language en =
    Sitecore.Globalization.Language.Parse("en");
  Sitecore.Globalization.Language da =
    Sitecore.Globalization.Language.Parse("da");

  const string Phrase = "Welcome!";

  // translate
  string enTranslation =
    Sitecore.Globalization.Translate.TextByLanguage(Phrase, en);
  string daTranslation =
    Sitecore.Globalization.Translate.TextByLanguage(Phrase, da);

  Xunit.Assert.Equal("en:Welcome!", enTranslation);
  Xunit.Assert.Equal("da:Welcome!", daTranslation);
}
```