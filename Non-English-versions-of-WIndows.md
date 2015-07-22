# Non-English versions of Windows

This article will explain how Performance Counters work in versions of Windows whose locale is not English, and how the plugin aims to handle that.

For better or worse, Microsoft decided that the localized Windows versions will also have their `object` and `counter` names translated. This will result is a very integrated view for admins, but makes it difficult to gather these metrics. Every translation of Windows would need its own configuration file.

Fortunately, Windows also provides a mapping from the English names to the localized names. Unfortunately, not vice versa. Also, great care seemed to have been taken to make the English Counter names unique. For other translations, not so much. So sometimes, two English names translate to the same localized name. That is why sometimes, it is needed to include/exclude more specifically than it would be necessary for the plain English system.

A perfect way to implement a plugin config for your localized Windows is if you have both an English and a localized instance. That way you can compare how the names are translated. An easy way to find out all the objects and counters is using the Windows Performance Monitor (`perfmon.exe`).

The plugin matches in the following way:
The (local) path to the performance counter is separated into its parts. The object and the counter name are then "backtranslated" into their (hopefully correct) English equivalents and the path is rebuilt. Matching occurs on that "English" path.

Note that instance names are not localized, so if the driver for your network card is in English but your Windows is not, the instance name will still be in English, but the object and counters will be in your local language.
