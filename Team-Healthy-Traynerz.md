## Healthy Traynerz

### Teammitglieder

* Kariem Hussein (@kariem / [kariem](https://github.com/kariem))
* Alexander Ott (@alexanderott / [alexanderott](https://github.com/alexanderott))
* Dominic Bartl (@dominic / [bartinger](https://github.com/bartinger))
* Stephan Giesau (@stegie / [pianomister](https://github.com/pianomister))

### Challenge: "Health Log for Athletes"

* _Demo_ (coming soon)
* [Code](https://github.com/insposo/health-log)
* _Presentation_ (coming soon)

### Architektur

* Watson APIs: from the [G-Cloud Cognitive APIs](https://github.com/IBM-Hackathon/cognitive-apis): [Medical Linguistic Analysis](https://github.com/IBM-Hackathon/cognitive-apis/blob/master/docs/howto-mla.md), ([API](https://cognitive-apis-g-cloud-dev.developer.eu.apiconnect.ibmcloud.com/node/131))
* Bluemix:
  * Compute via Cloud Foundry for backend using [Node.js Buildpack](https://console.ng.bluemix.net/catalog/starters/sdk-for-nodejs)
  * [ClearDB MySQL service connection](https://console.ng.bluemix.net/catalog/services/cleardb-mysql-database)
* Other Services
  * [Firebase](https://firebase.google.com/docs/hosting/) for frontend hosting
  * [Vision API](https://cloud.google.com/vision/) for OCR
* Runtime: [NodeJS](https://nodejs.org/), [Angular](https://angular.io)