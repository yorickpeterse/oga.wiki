> **Q: Are there any plans to make Oga pure C/Java or at least use more of it?**

No. While the XML lexer is partially written in C/Java I have no interest in
adding more of this to the Oga codebase. The reason for using C/Java here is
performance: Ruby sadly is not fast enough to parse XML in pure Ruby regardless
of the implementation.

As an example, early benchmarks showed that just lexing 10MB of XML would take
around 5 seconds using a pure Ruby lexer. Using a C/Java and Ruby hybrid on the
other hand reduced this to 500 _miliseconds_.

While a pure C/Java solution would in theory be faster it would also be a lot
more painful to maintain. I'm also not really good at writing proper C and/or
Java, plus I hate both languages so I prefer to avoid them.

> **Q: Will Oga ever be as fast or faster than Nokogiri?**

Highly unlikely. While high performance is crucial it's simply not feasible to
write an XML parsing library in Ruby capable of outperforming a highly optimized
C library (libxml). Of course Oga can be fast when compared to other Ruby
parsers, but it's unlikely to ever beat libxml.

> **Q: OMG isn't parsing XML/HTML super hard?**

Actually it's not that bad. XML itself is fairly easy to parse (given you're
familiar with writing parsers). HTML does have some annoying differences
compared to XML but dealing with them doesn't require a doctoral degree in
mathematics.

As an example, HTML5 allows certain self-closing tags to omit the closing slash.
In other words, `<link href="foo.css"/>` and `<link href="foo.css">` are both
valid.

Two other examples are `<script>` and `<style>` tags. Unlike other tags their
entire contents have to be parsed as plain text. If they were to be parsed as
regular tags then JavaScript code such as `if (X<Y)` could mess up the parser
(due to the use of `<Y`).

One tricky aspect is handling of invalid HTML. While XML is usually well
formatted for some reason a lot of people out there are *really* bad at writing
well formatted HTML. Missing closing tags being one of the most common mistakes.

> **Q: Why are you writing an XML parser? Why not use Nokogiri?**

See the following links:

* https://github.com/YorickPeterse/oga#why-another-htmlxml-parser
* https://github.com/YorickPeterse/oga/issues/14
* https://github.com/sparklemotion/nokogiri/issues/1047

In short, because Nokogiri doesn't work. It works, mostly, on MRI due to the
lack of proper multi-threading support. on JRuby it works because it uses a
totally different, pure Java codebase that doesn't rely on libxml (that I know
of).

On Rubinius on the other hand we're left with the buggy C extension that in most
extreme cases causes my applications to crash within 30 seconds of starting them
up. This doesn't happen just once, it happens every time. As a result this is
blocking me from using Rubinius which in turn lead me to start working on an
alternative.

> **Q: Are you interested in including Oga in Ruby's standard library?**

No. Doing so would make my life more difficult with no gain whatsoever. The
standard library already has REXML, even though it's not very pleasant to work
with.