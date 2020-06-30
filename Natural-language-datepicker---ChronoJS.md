## What is natural language processing (NLP)?
Natural language processing is making computers understand more human language. For example, think of how your personal assistant on your phone can take your input ("Hey google, how's the weather tomorrow?) and break it down into something more meaningful to a computer. 

In our case that means taking the way a person would describe a date, i.e. today, tomorrow, next week, and converting that to something like 27/6/2020. 

![newdatepicker](https://user-images.githubusercontent.com/43336468/85734677-79859480-b6fd-11ea-92a3-c39cf0e2f214.png)

## Why would we use natural language processing?
Natural languange processing, like the name suggests, is a more natural way of interacting with your device. Instead of having to learn what your computers likes or how it expects you to do certain actions, the computer now learns what YOU like and how YOU already interact with others in your daily life. 

Think of the first programmers, they had to speak the computers language, entering punch cards containing code to communicate with the first computers 70 years ago, now we have all these amazing new tools and ways to interact with our devices, opening up new opportunities and opening up to a whole new audience.

## NLP and datepickers
Natural language processing could be a great addition for datepickers because it allows people who are unable to navigate a traditional datepicker to select a date with much greater ease. It also allows for an actual voice driven implementation of a datepicker in your ticketflow!

So, you know the what and why, but now you want to know how? well, for my latest project redesigning the Rijksmuseum ticketflow i used [ChronoJS](https://github.com/wanasit/chrono).
This NLP is a NPM package specifically built for datepickers. Out of the box it comes with english support only, if you want to write something in your own language you'll have to write that yourself. Thankfully, ChronoJS has some relatively easy ways of adjusting the package to your own needs.

**All it takes to parse a date is the following code**

    chrono.parseDate('An appointment on Sep 12-13');
    // Fri Sep 12 2014 12:00:00 GMT-0500 (CDT)
 

**To add your own input processing**

    var christmasParser = new chrono.Parser();

    // Provide search pattern
    christmasParser.pattern = function () { return /Christmas/i; };

    // This function will be called when matched pattern is found
    christmasParser.extract = function(text, ref, match, opt) { 
    
    // Return a parsed result, that is 25 December
    return new chrono.ParsedResult({
        ref: ref,
        text: match[0],
        index: match.index,
        start: {    
            day: 25, 
            month: 12, 
        }
    });
    };

    // Create a new custom Chrono. The initial pipeline 'option' can also be specified as 
    // - new chrono.Chrono(exports.options.strictOption())
    // - new chrono.Chrono(exports.options.casualOption())
    var custom = new chrono.Chrono();
    custom.parsers.push(christmasParser);

    custom.parseDate("I'll arrive at 2.30AM on Christmas night");
    // Wed Dec 25 2013 02:30:00 GMT+0900 (JST)

This piece of code allows you to couple your own inputs to already supported inputs, in this example, it takes the input "christmas" and couples it to the 25th of december this year.
Using this, i was able to add a lot of functionality in dutch, instead of just supporting english.


## Conclusion
Chrono supports a lot, and although the documentation isn't great but it's definitely a powerful tool with a lot of potential if you are willing to put in the time tinkering with it. Chrono is a tool you need to try out if you have an interest in NLP's. 
