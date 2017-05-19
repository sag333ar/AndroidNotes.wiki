#### Supporting Localization
Settings for Values. For example, if we wish to support Hindi language, values folder name would be `values-b+hi`.
Make sure you add `-b+` between `values` and language code `hi`.
Here are few examples.

* `values-b+mr` for Marathi.
* `values-b+en` for English.
* `values-b+gu` for Gujarati.

```
values/
    strings.xml
values-b+es/
    strings.xml
```
Settings for Mipmaps or Assets

```
mipmap/
    country_flag.png
mipmap-b+es+ES/
    country_flag.png
```