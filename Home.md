Here one can find some notes about the development of this project.

## Issues / questions while developing
* Accessing webview HTML Element via Angular/Typescript. What is the right way?
* Is content script injection the best practice way to go?
* WebdriverIO is made to run in a node.js environment and not in a "browser". Webpack can't handle it, so I must look for alternatives. A legit approach would be, to start a node child process, which handles so called resource files. These files can be considered as the communication layer to selenium-grid.
* Using Selenium version 3.9.1 you must not specify the crome webdriver.
* content script bundling via webpack
* communication between webview and parent via electrons ipcRenderer and webviews preload script attribute
* Selenium-Webdriver Js instead of Webdriver IO
* Webview preload script instead of content scripts
* Do I have to read/write Screenshots from filesystem?
* how to handle path, package, fs issues?
* Whole page screenshots vs section screenshots
* OpenCV fertig gebaut ins repo... TODO: Natives Modul im nachhinein bauen
* preBuild opencv causes node heap overflow
* Output preload scripts?

## Css generator libraries
* [CSS Selector Generator](https://github.com/fczbkk/css-selector-generator)
* [finder](https://github.com/antonmedv/finder)
* [getQuerySelector](https://github.com/thomaspeklak/get-query-selector)
* [optimal select](https://github.com/Autarc/optimal-select)
* [selector-query](https://github.com/olivierrr/selector-query)

## Fragen Teil 1:
* Forschritt Sekretariat
* Kooperation mit Materna aufs Deckblatt?
* Struktur der Arbeit
* Wann sollte zitiert werden?
* Wann sollte definiert werden?
* Tipps zur Literaturrecherche
* Kolloquiumsverteiler - wie komme ich da rein?

## Fragen Teil 2:
* Robula+ Copyright issues?
* opencv Alternativen
* welche HtmlElemente soll ich als Referenz für BoundingBox Transposition verwenden
* Sequence neu Aufnehmen oder Action?
* xpath Ausdruck das non plus ultra?
* False Positives?

## Vergleichbare Tools zur Evaluation
* http://toolsqa.com/silk-webdriver/silk-webdriver-tutorial/

## Fragen Reko 3:
* Welche Lizenz für ChRec?
* Was ist mit dem Verteiler?
* Warum sind Selektoren Generell so instabil (Lektüre)
* Wie generiere ich Selenium Java Code genau?
* Wie soll die ALEX integration aussehen?

https://choosealicense.com/

## Evaluation
* Element not visible Error
* Some Selectors are not found weil Seite noch nicht finished loading