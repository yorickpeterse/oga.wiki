This page lists the various problems people experience or have experienced with
Nokogiri (in no particular order). Most of these have been migrated here from
<https://github.com/YorickPeterse/oga/issues/14>.

## @yorickpeterse

* Nokogiri is very unstable on Rubinius, see [sparklemotion/nokogiri#1047](https://github.com/sparklemotion/nokogiri/issues/1047)
* Nokogiri ships libxml and unless you set an environment variable will compile it upon Gem installation. On EC2 this takes around 10 minutes or so.
* Nokogiri is written in C and a total pain to debug
* Nokogiri caches a bunch of things (in particular CSS selectors) on class level and uses locks for this to make it "thread safe", these caches keep growing forever
* Nokogiri doesn't offer any sane APIs for parsing large HTML/XML documents. The pull parser only supports XML and the SAX API is a total train wreck
* Nokogiri's documentation is limited and not very beginner friendly

## @slaught

* +1 to this being a big problem: [sparklemotion/nokogiri#1047](https://github.com/sparklemotion/nokogiri/issues/1047)
* Not fully thread safe
* Bad abstractions over libxml. 

## @postmodern

* JRuby support, see [sparklemotion/nokogiri#521](https://github.com/sparklemotion/nokogiri/issues/521)
* The [weak detection](https://github.com/sparklemotion/nokogiri/blob/master/lib/nokogiri/xml/node.rb#L106) of CSS-path vs. XPath. I prefer how jQuery differentiates between CSS-path and XPath.
* Cannot use XPath/CSS-path with SAX. It should be possible to convert XPath/CSS-path into state machines that match each node incrementally.
* When parsing large and complex XML documents (+5Mb), Nokogiri will create Ruby objects for every libxml2 node. Would rather prefer an opaque lazy interface to the libxml2 document.
* `Nokogiri::HTML` and libxml2's HTML support is not as forgiving of malformed HTML as Gecko or WebKit.
* `Nokogiri::XSLT`, which requires libxslt1, should be a separate library.
* Poor documentation of XPath selectors and supported functions. Usually end up searching Nokogiri's Google Groups or StackOverflow.
* The security risks of vendoring libxml2.
* The name; oga isn't much better. Please stop with the cryptic names.

## @ryanstout

* 2nded, the jruby version behaves completely differently. Namespaces also don't work in jruby.

## @ddfreyne

Nokogiri on JRuby is unusably buggy. Take a look at these issues I reported:

* [sparklemotion/nokogiri#1077](https://github.com/sparklemotion/nokogiri/issues/1077)
* [sparklemotion/nokogiri#1078](https://github.com/sparklemotion/nokogiri/issues/1078)
* [sparklemotion/nokogiri#1079](https://github.com/sparklemotion/nokogiri/issues/1079)
* [sparklemotion/nokogiri#1080](https://github.com/sparklemotion/nokogiri/issues/1080)
* [sparklemotion/nokogiri#1081](https://github.com/sparklemotion/nokogiri/issues/1081)
* [sparklemotion/nokogiri#1084](https://github.com/sparklemotion/nokogiri/issues/1084)

All of these issues were uncovered by the nanoc test cases.

## @jrochkind

Difficulty/slowness of compilation is my biggest painpoint for sure. In current
variations that  can take minutes to compile. And on some servers I still have
to go installing various supporting libraries at the right versions to get a
succesful compile. 

Next painpoint would be nokogiri's inconsistency in some places in how it
handles XML namespaces. The API is inconsistent and works different ways in
different places. 

## @kyledrake

I need to parse in a malformed HTML document, make changes to some of the attributes, and then output it minimally processed. Nokogiri heavily processes the document.

The example document I'm looking at starts out like this:

```
<link rel="shortcut icon" href="/favicon2.gif">
<html>
<body>
<body background="/Test_2.gif">
<body onload="blink();">

<div align="center">
 
<TITLE>Site Name</TITLE>
```

This is definitely not valid HTML, but the browser renders it just fine. When I output Nokogiri, it removes the second and third body tags, but I need them to stay there otherwise the background on the site I'm looking at goes away.

I've been told Hpricot is good for situations like this, but it's no longer maintained.

Oga just throws a Racc parse error when I feed it this document.

I'm not pretending this is a useful feature for most people, but I would love to be able to process crazy documents like this without having to resort to regex craziness.