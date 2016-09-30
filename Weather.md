[Hamburg](https://github.com/IBM-Hackathon/Hamburg2016/wiki) > [Howto](https://github.com/IBM-Hackathon/Hamburg2016/wiki/Howto) > Weather

# Weather

## Read this first

* [API Common Usage & Style Guide](https://docs.google.com/document/d/1nOmM3BvDohJ1T8dBRILLCXaeCPrO9W44y3mAzmp2kms)

## Beispiele (Examples)

### Aktuelle Bedingungen (Current Conditions)

* API: [Current Conditions (Weather Observations)](https://docs.google.com/document/d/1xwdpIEBUNYJIQWdZGmxV1nJ_OPFxoUbsv8X582_1wWs)
* Beispiele: Hamburg, via
  * geocode: https://api.weather.com/v1/geocode/53/10/observations/current.xml?language=de-DE&units=m&apiKey=...
  * Postleitzahl: https://api.weather.com/v1/location/20097:4:DE/observations/current.xml?language=de-DE&units=m&apiKey=...

### Vorhersage (Forecast)

* API: [Standard Hourly Forecast](https://docs.google.com/document/d/1AeeMxHxsKBWx6AqVWjaOPKfaeg17zWe0jOKPAqMLaqc)
* Beispiel: 48h Wettervorhersage für Hamburg
  * JSON: https://api.weather.com/v1/geocode/53/10/forecast/hourly/48hour.json?language=de-DE&units=m&apiKey=...
  * XML:  https://api.weather.com/v1/geocode/53/10/forecast/hourly/48hour.xml?language=de-DE&units=m&apiKey=...

### Gesundheit und mehr (Calculated Lifestyle Indices)

* UV-Strahlung: https://api.weather.com/v2/indices/uv/hourly/48hour?geocode=53,10&language=de-DE&format=xml&apiKey=...
* Pollen: https://api.weather.com/v2/indices/pollen/daypart/3day?geocode=53,10&language=de-DE&format=xml&apiKey=...
* Atmung: https://api.weather.com/v2/indices/breathing/daypart/3day?geocode=53,10&language=de-DE&format=xml&apiKey=...
* Mücken: https://api.weather.com/v2/indices/mosquito/daily/3day?geocode=53,10&language=de-DE&format=xml&apiKey=...
* Ausflugswetter: https://api.weather.com/v2/indices/travel/daypart/3day?geocode=53,10&language=de-DE&format=xml&apiKey=...
* Wetterschmerzen: https://api.weather.com/v2/indices/achePain/daypart/3day?geocode=53,10&language=de-DE&format=xml&apiKey=...
* Garten wässern: https://api.weather.com/v2/indices/wateringNeeds/daypart/3day?geocode=53,10&language=de-DE&format=xml&apiKey=..

Die Vorhersagezeiträume können variiert werden, z.B. .../wateringNeeds/daypart/15day?...

### Visualisierung (Visualization)

* [Icon Overview](https://docs.google.com/document/d/1qpc4QN3YDpGDGGNYVINh7tfeulcZ4fxPSC5f4KzpR_U)
* [Folder with PNGs and SVGs](https://drive.google.com/drive/folders/0B6fWQWXuE09OOWtBOXJNX190TDQ)
