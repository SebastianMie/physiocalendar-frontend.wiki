**Update 25.01: Nach Rücksprache mit Kunden wurde sich für Vue + TS entschieden aufgrund der einfacheren Umsetzbarkeit**

## Technologien und Tools

* IDE: VS Code mit ~~JavaFX Plugins nach [diesem Video](https://www.youtube.com/watch?v=H67COH9F718)~~
* Frontend/Backend (nicht getrennt): ~~[Java FX 17 mit JDK 17 und Maven](https://openjfx.io/openjfx-docs/#install-java)~~ Vue.js 2 mit Vuetify und TypeScript
* Target Resolution: 1080p für 14 Zoll Display (wenn möglich testen auf passendem Gerät)

## CI/CD und Branching
* Build Pipeline mit Github Actions ~~([Java with Maven by GitHub Actions](https://help.github.com/actions/language-and-framework-guides/building-and-testing-java-with-maven))~~ ([Node.js by GitHub Actions](https://github.com/actions/setup-node))
  * Ausführung der Pipeline bei jedem Push (soll immer sauber durchlaufen)
* Gitflow, Stundendokumentation wird nicht mehr versioniert
  * Master-Branch und Feature-Branches
  * Zusammenführung per PR
  * Prüfung von Mergebarkeit mit CI-Pipeline bei PRs
  * Erstellung von Ausführbaren .jar oder .exe bei jedem PR

## UML-Klassendiagramm
~~Alle Attribute wurden auf private gesetzt, getter und setter wurden zur besseren Lesbarkeit nicht eingezeichnet.~~

### Deutsch

![](https://github.com/astrutz/physiocalendar/blob/master/docs/systemarchitecture/Class%20Model.png)

### Englisch

![](https://github.com/astrutz/physiocalendar/blob/master/docs/systemarchitecture/Class%20Model%20EN.png)

### Englisch mit Methoden
tbd, eventuell nicht benötigt