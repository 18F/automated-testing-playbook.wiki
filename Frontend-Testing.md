Testing is much simpler in a controlled environment, be it a specific platform, distribution, interpreter version, or shell. But front-end designers and developers have another dimension in their testing matrix: the web browser.

## Web Browsers: The Environment Multiverse
The web browser universe has a storied history. Each version of every web browser, on the ever-growing list of available operating systems and devices, has its own shortcomings, bugs and [quirks]. Before automatic updating became the norm, users were left to upgrade their web browsers manually, which has led over the years to a very long tail of unique browser/version/platform combinations.

Most notably, Microsoft's [Internet Explorer 8], also known as IE8, was released for Windows XP in 2009. It drew the ire of the web design community for its lackluster support of web standards adopted by all of the other major browsers at the time, including [Google Chrome], [Firefox] and [Safari]. Though Microsoft made great strides toward web standards compliance with IE9, the browser was only made available on Windows Vista. Many public and private IT departments lagged in their adoption of Vista, preventing millions of users from upgrading to IE9. Vista adoption was so poor that (as of this writing) XP usage remains at [over 18% of all operating systems](http://en.wikipedia.org/wiki/Usage_share_of_operating_systems), meaning that many Windows users who haven't sought out a better third-party browser on their own are still stuck using IE8—almost *six years* after its release, and near four years after the release of its successor.

Four years is practically an eternity in the fast-moving world of web browsers. Even among relatively standards-compliant (so-called "modern") web browsers, obscure bugs and subtle implementation details can lead to dramatic differences in appearance and interactivity from one to the next. For instance, notorious bugs and quirks plagued early releases of Apple's [Safari] and Mobile Safari browsers (for OS X and iOS, respectively), forcing web designers to concoct bizarre workarounds (*cite*) in their CSS and JavaScript that will long outlive their targets.

As the number of browsers, versions, platforms and devices multiplies, so does the number of hacks that web designers must employ in the service of providing access to their content. The proliferation of front-end development frameworks such as [Angular], [Backbone] and [React] further complicates matters: testing every feature of your app on your preferred browser may be time-consuming enough as it is. How is a web designer expected to manage testing all of the other common web browsers?

Enter [Selenium], [Sauce] and [Zuul].

## Selenium
[Selenium] is a browser automation suite. Selenium's [WebDriver] API gives you programmatic control of several popular web browsers from practically any language. For instance, I can use Python to script interactions with Chrome on my laptop, and I can wrap those interactions in unit tests to ensure that HTML, JavaScript, and even CSS changes don't introduce visual bugs or interactivity issues in my web app. You can use the [Selenium IDE](http://docs.seleniumhq.org/projects/ide/) to record, edit and debug scripted interactions, and [Selenium Remote-Control](http://docs.seleniumhq.org/projects/remote-control/) gives you access to the WebDriver protocol over HTTP, so you can script browsers on other real and virtual operating systems.

## Sauce Labs
[Sauce Labs] runs Selenium tests on virtualized operating systems in the cloud. With Sauce I can start up a clean copy of Windows XP running IE8 and test my web app interactively, either in my own web browser or a standalone application. Sauce also exposes the Selenium [WebDriver] protocol, allowing you to run tests the same virtualized OSs.

## Zuul
[Zuul] is a command line tool for running unit tests in one or more browsers via [Sauce Labs]. Just write a [YAML configuration](https://github.com/defunctzombie/zuul/wiki/Cloud-testing#3-select-browsers-to-test) describing which browsers you want to run your tests in, [give it](https://github.com/defunctzombie/zuul/wiki/Cloud-testing#2-educate-zuul) your Sauce credentials, and [point it](https://github.com/defunctzombie/zuul/wiki/Cloud-testing#4-run-zuul) at your JavaScript unit tests. Zuul bundles your tests using [browserify] and serves them up over a publicly available (and secure) connection using [localtunnel], then tells Sauce to start up one or more browser sessions, run the tests in each, and reports back on the success of each session's test.

## Continuous Integration
Continuous integration tools like [Travis CI] can automatically run tests for your GitHub projects whenever you push new commits. Travis knows how to test Node.js apps (it just runs `npm test`), so getting it to run your Zuul tests is as simple as:

```json
{
  "name": "my-great-app",
  "scripts": {
    "test": "zuul -- tests.js"
  },
  "devDependencies": [
    "zuul"
  ]
}
```

[Aight], a collection of JavaScript shims that eases development in IE8 and IE9, does exactly this: the [Zuul configuration](https://github.com/shawnbot/aight/blob/master/.zuul.yml) tells it to run tests in Internet Explorer 8 and 9, and the [Travis configuration](https://github.com/shawnbot/aight/blob/master/.travis.yml) just tells Travis that it to run whatever the [package.json](https://github.com/shawnbot/aight/blob/master/package.json) [tells it to](https://github.com/shawnbot/aight/blob/master/package.json#L23). So whenever I push a commit to `master`, Travis runs `npm test` and passes along my secure Sauce credentials to [Zuul], which reads the config and tells [Sauce Labs] to run two new tests. If everything works out, the image below will say "build passing":

![](https://camo.githubusercontent.com/87c727dbd58cf92893ffecb09ca4cde54f3ce0ac/68747470733a2f2f7472617669732d63692e6f72672f736861776e626f742f61696768742e737667)

[Selenium]: http://www.seleniumhq.org/
[WebDriver]: http://docs.seleniumhq.org/projects/webdriver/
[Sauce Labs]: http://saucelabs.com/
[Sauce]: http://saucelabs.com/
[Zuul]: https://github.com/defunctzombie/zuul
[quirks]: http://en.wikipedia.org/wiki/Quirks_mode
[Firefox]: http://en.wikipedia.org/wiki/Firefox
[Google Chrome]: http://en.wikipedia.org/wiki/Google_Chrome
[Safari]: http://en.wikipedia.org/wiki/Safari_(web_browser)
[Internet Explorer]: http://en.wikipedia.org/wiki/Internet_Explorer
[Internet Explorer 8]: http://en.wikipedia.org/wiki/Internet_Explorer#Windows_Internet_Explorer_8
[browserify]: http://browserify.org/
[localtunnel]: https://localtunnel.me/
[Travis CI]: https://travis-ci.org/
[Aight]: https://github.com/shawnbot/aight