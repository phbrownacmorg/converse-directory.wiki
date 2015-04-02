How to create the data?

One possibility (thanks, ChriSean!): a data-generating Web site, such as [https://www.mockaroo.com/](https://www.mockaroo.com/).  The mockaroo schema we got is at [https://www.mockaroo.com/2e5a6bd0](https://www.mockaroo.com/2e5a6bd0).

Turns out that Web sites (even mockaroo, which is really pretty good!) don't handle interrelationships between data very well.  Suggestion: use the Web site for the stuff that's easy to do on the Web site, and then write a filter program (Python, Javascript, whatever) to post-process the data and make the interrelationships work.