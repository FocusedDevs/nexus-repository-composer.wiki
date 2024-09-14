# Background
The goal is to improve the Nexus Repository Composer Plugin. To do so, we would like to see the differences in the composer APIs, between Nexus Repository Composer Plugin and, for example, https://packagist.org/.

Therefore, we thought about a tool, which does the requests, which composer does, and compares the responses. To be more flexible, we extended the tool, that it can do any requests and compares them.

# response-differ
The [response-differ](https://github.com/FocusedDevs/response-differ) is a tool, which takes a list of URLs and compares the responses. At first, the tool is basic and just runs simple GET requests. The README explains, how to use the response-differ.