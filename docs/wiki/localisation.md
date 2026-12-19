\# Localization



While Inscryption already provides translations for a number of languages, these only apply to the base game's text, meaning any modded content is stuck in the language it was written in.



To alleviate this problem, the API provides support for adding new translations and even new languages.



\## Adding New Translations

If you want to add your own translations to Inscryption you can use the API's localization system.

```csharp

LocalizationManager.Translate("MyModGUID", null, "Hello", "안녕하세요", Language.Korean);

```



\## Default Languages



The default supported languages are listed in the table below.



| Suffix | Language    |

|--------|-------------|

| `fr`     | French      |

| `it`     | Italian     |

| `de`     | German      |

| `es`     | Spanish     |

| `pt`     | Portuguese  |

| `tr`     | Turkish     |

| `ru`     | Russian     |

| `ja`     | Japanese    |

| `ko`     | Korean      |

| `zhcn`   | Chinese (Simplified) |

| `zhtw`   | Chinese (Traditional)|



\## Adding New Languages

If you want to translate into an unsupported language, you can add a new language and translation like so:

```csharp

LocalizationManager.NewLanguage("MyModGUID", "Polish", "PL", "Reset With Polish", pathToCSV);

```



Your language file must be a `.csv`, and formatted in the following way so the API can read it properly:

```

Column1,Column10,PL

TALKING\_STOAT\_DIALOGUE\_STOATSACRIFICE\_REPEAT\_#2\_852\_M,Again...,Ponownie...

\_OPPONENTSKIPTURN\_REPEAT\_#1\_558\_M,Pass.,Przechodzić.

```

