
# DinosaurJS 2018

```
var confInfo = {
	'website': 'dinosaurjs.org',
	'when': 'June 21-22 2018',
	'where': 'Denver, CO',
	'attendees': [ 'Andrew Serff' ]
}
```

DinosaurJS just started a few years ago (I think this was year 3) and is a pretty small conference. Day 1 consisted of keynote speakers that everyone went to. Day 2 they added some training classes that were held at the [Turing School](https://www.turing.io/) in Denver. I found the Turing School interesting as I hadn't heard of them before. They offer a boot camp "become a coder" course that's 7 months long. They also have a Try Coding for a Weekend class for people who aren't sure if software development is for them. You can check it out here: [https://trycoding.turing.io/](https://trycoding.turing.io/)

## Day 1

What to Expect When Your Expecting - Testing
@emilyemorehouse

Tests only catch bug when:
1. You run your tests
2. Your test captures your bug

Testing approaches:
* How do i know this software is correct
* How can I break this?

Visual Regression Tests:
* Approaches:
    * Screenshots and “Golden Images"
    * An image diff-ing library
Headless testing
Use Google's Puppeteer - Headless Chrome API - https://github.com/GoogleChrome/puppeteer

Resemble.js - https://github.com/HuddleEng/Resemble.js?files=1
Jest and Enzyme (good for react)

Pretty cool. you take gold copy screen shots and then when you make updates, you get it to compare a current screenshot to the gold copy. It can tell you and show you what changed.   



### Houdini - How you too can write a Browser Rendering engine
bit.ly/houdini-dinosaur

This might be a good overview: https://www.smashingmagazine.com/2016/03/houdini-maybe-the-most-exciting-development-in-css-youve-never-heard-of/

### software is eating the world
waffle.io - development first project management
Looks really cool, but only works with github. They might add bitbucket support. 

### The Critical Request
Ben Schwarz @benschwarz
calibreapp.com

Users lose focus after 1 second
Abondment happens after 10 seconds

A Critical request is one that contains an asset that is essential to the content within the users viewport

Show priority column in the Chrome dev tools
* HTML (Highest)
* Styles (Highest)
* Images (Low or Medium)
* XHR/Fetch (High)
* Fonts (highest)
* Scripts (Low, Medium or High)

He used Chrome dev tools performance tab. Turn on screenshots, slow down the network and CPU. Load your site and you can see what it looks like as it loads. 

Fonts:
Use Preload
<link rel=“preload” href=“font.woff” as=“font” crossorigin /> (crossorign is required for fonts)

You can also add font-display: swap if you host your own fonts. So it will use some alternative font unit it gets the real one. 

The Performance Advocate’s Manifesto
1. Performance is a baseline requirement
2. Every addition has a cost, therefore it should have e value
3. Performance testing should be automated

### Bridging the disconnect - making software to make a statement
Chris Bolin @bolinchris

Constant Connection == Constant Distraction
Want to be productive, go offline

He did a project called "offline only” you had to disconnect from the internet to view any of the content. 

The medium is the message - text verses talking in person
novelty makes things stick
participation - require people to do something to join the experience. 
relevance - make it relevant to your audience

Don’t forget what privilege we have. We aren’t ninjas, we are like Gutenberg. He was surrounded by people who can read, so he created a way to distribute content to read. 

Service workers can be used to provide 

Public Project Checklist:
* HTTPS
* CDN
* Open Graph

thedisconnect.co/one

bridging.thedisconnect.co - slides

### Help me WebAssembly, you’re my only hope. 
@_jayphelps
Jay Phelps - Previously Netflix now this dot.co

WebAssembly (wasm) 

Fast to load and execute
Safe and Portable

You can compile C/C++ and Rust to the web. Java, OCml etc are coming.  

When should I target WebAssembly?
* Heavily CPU bound applications
* Gaming
* d3-wasm-force 

WebAssembly is a stack machine language

What’s still missing?
* Direct access to Web APIs - still has to use javascript
* Garbage Collection
* Multi-threading

### Compilers - The Next Frontier in Web Performance
Chad Hietala @chadhietala

Lost of different ‘compilers’:
* Minifiers
* Manglers
* Optimizers

Glimmer VM

### How you program your GPU
Max Bitter

GLSL is a js binding to webgl

thebookofshaders.com

glslify - bundler for glsl files. Like browserify for glsl

### Emphatic design systems
Jennifer Wong

What is a design system
* a complete set of design standard and tools to help implement it. 
* Pattern library
* Component library
* Style guide

Examples:
* Spectrum
* Us web design system (18F)
* Material design??

Plop.js - boiler plate code generator based on templates. 

Design system should be part of on boarding

ReactStudio - let designers visually build components and it will spit out react. 

Tools:
Storybook - UI dev environment
UX Pin 

Take away: Think about who will be using your software and what you are making them do

### Power, influence, 
Juan, buritica, works at Splice

What authority sure an engineer have?

Do we empower our employees with that authority we hired then to wield?

Authority comes with trust

Arch decisions require higher trust then implementation ones. 

Managers lose autonomy. Their time becomes the teams. - so true

Leadership takes time effort and trust.

You don't have to be a manager to be a leader.

## Day 2

I went to two trainings this day. The first was about Serverless design, but it really turned into a "how to use Azure" by a microsoft guy. It was also in a room with a really loud air handler and it was just hard to hear. It was all hands on so I didn't really have any notes. The last session I went to was:

### Technical Writing for Developers

Meeka Gayhart @ccanduc

Technical Writing best practices:
http://www.translationparty.com/

- You put in a sentence and it will automatically translate it back and forth between english and japanese until the translations stop changing. It is supposed to point out phrases that are too complicate or "lost in translation" so you write in ways that don't lose people. 


Jargon and domain specific knowledge.  - Depends on audience familiarity. 

* Who are you selling your product (idea, etc) to?
* Who do you have a responsibility toward?

Watch out for:
Unneeded words: (already) existing
Needless complex: don’t use big fancy words. 

Lint-ers:
alex.js.com/#demo
textlint.github.io/playground
github.com/btford/write-good
proselint.com/write/
https://www.grammarly.com/

We should run some job openings through those Linters!

Explain why you are asking questions in RFCs or Surveys. 

https://bit.ly/2K4ETwB

We did a bunch of activities like played "Telephone" by writing a description of a product and then you passed it to the person next to you. They read it and then had to re-write it from memory. Then they pass it to the person next to them and they do the same thing. How do you think the final version sounded?  



