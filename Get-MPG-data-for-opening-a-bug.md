# Get MPG data for opening a bug

Some bugs troubleshooting would require MPG data ; the content of HTTP requests received (`GET` requests) or sent (`POST` requests) from/to MPG website:

* home : `GET /user/dashboard`
* coach: `GET /league/[yourLeagueId]/coach`
* transfer : `GET /league/[yourLeagueId]/transfer/buy`
* team update : `POST /league/[yourLeagueId]/coach`

To catch them, you should use the **network debug tool** of your internet brower. It is accessible via the **F12** key (Details : [Firefox](https://developer.mozilla.org/en-US/docs/Tools/Network_Monitor) / [Chrome](https://developers.google.com/web/tools/chrome-devtools/network/) / [Edge](https://docs.microsoft.com/en-us/microsoft-edge/devtools-guide/network)).

## Activate browser network monitor

Sample with FireFox and `GET /league/[yourLeagueId]/coach` page.

Connect on MPG website, active the *debug mode* with F12 and:
1. Select monitor network
1. Click on MPG feature

![](https://user-images.githubusercontent.com/2912441/62567197-00821200-b88b-11e9-9ed6-413949ea7ad4.png)

## Catch GET content

Process to use for:
* home : `GET /user/dashboard`
* coach: `GET /league/[yourLeagueId]/coach`
* transfer : `GET /league/[yourLeagueId]/transfer/buy`

When feature click done, the requests will be displayed in the network monitor:
1. Find the wanted request and click on it
2. Click on *Reponse* tab on the right of debug tool
3. At the bottom of page, copy/paste the **brut** content of response request

![](https://user-images.githubusercontent.com/2912441/62567457-869e5880-b88b-11e9-976c-5c21bd1504a6.png)

Add this content in bug description, using file upload or [code block](https://help.github.com/en/articles/creating-and-highlighting-code-blocks).

## Catch POST content

Process to use for:
* team update : `POST /league/[yourLeagueId]/coach`

When feature click done, the requests will be displayed in the network monitor:
1. Find the wanted request and click on it
2. Click on *Parameters* tab on the right of debug tool
3. At the bottom of page, copy/paste the **brut** content of parameters request

![](https://user-images.githubusercontent.com/2912441/62567997-9ec2a780-b88c-11e9-9189-c5a7da3d9468.png)

Add this content in bug description, using file upload or [code block](https://help.github.com/en/articles/creating-and-highlighting-code-blocks).

## API requests catch notes

The wanted requests are:
* The one done on https://api.monpetitgazon.com/ (some requests can have the same suffix if you are using the search filter) ; details can be found in **Headers** tab of network monitor
* The `GET` or `POST` http verbs. The `OPTIONS` http verbs are used for other needs in API usage and useless for bugs analysis 
