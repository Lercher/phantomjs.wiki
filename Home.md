## This Fork

See [branch 1.9lercher](https://github.com/Lercher/phantomjs/tree/1.9lercher) and as a newbe mistake also the 1.9 branch.

The primary goal was to be able to get hold of the text that is actually rendered to a specific page number in a PDF document. This fork adds some windows specific features to the 1.9 branch of PhantomJS
* Codepage 437 support for proper cmd.exe console logs
* fs API extension: formatDateTime() to use Qt's date and time formatting options to JavaScript
* fs API extension: createTempFile() to get a path to a unique local temp file
* fs API extension: msmqSendUtf8StringTransactional() and msmqSendUtf8String() to send strings to a (non)transactional message queue (MSMQ). Strings are encoded as UTF-8 byte arrays (VT_UI1|VT_ARRAY).
* webpage API extension: paperSize.onPage adds a JavaScript callback to capture all the strings that were output to a specific pageNumber when rendering PDF
* resource loads (images, stylesheets, iframes) for headers and footers for PDF rendering.

## Get Started

* [Download and Installation](http://phantomjs.org/download.html)
* [Build from Source](http://phantomjs.org/build.html)
* [Release Notes](http://phantomjs.org/releases.html)

## Learn

* [[Quick Start|Quick Start]]
* [[Headless Testing|Headless Testing]]
* [[Screen Capture|Screen Capture]]
* [[Network Monitoring|Network Monitoring]]
* [[Page Automation|Page Automation]]
* [[Inter-Process Communication|Inter-Process Communication]]
* [[API Reference|API Reference]]

## Get Help

Something does not work?

* [[Troubleshooting|Troubleshooting]]
* [Frequently Asked Question](http://phantomjs.org/faq.html) (FAQ)
* [[Support|Support]]

## Explore

* [[Examples|Examples]]
* [[Best Practices|Best Practices]]
* [[Tips and Tricks|Tips and Tricks]]
* [[Supported Web Standards|Supported Web Standards]]
* [[Buzz|Buzz]]: blog posts, articles, etc
* [[Who's Using PhantomJS?|Users]]
* [[Related Projects|Related Projects]]

## Contribute

* [Contribution Guide](https://github.com/ariya/phantomjs/blob/master/CONTRIBUTING.md)
* [[Source Code|Source Code]]
* [[Test Suite|Test Suite]]
* [[Release Preparation|Release Preparation]]
* [[How to Report A Crash|Crash Reporting]]

