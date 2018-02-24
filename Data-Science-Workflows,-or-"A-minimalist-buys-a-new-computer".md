**I just want the fucking tutorial (link to the tutorial part).**

I've made a choice to take my personal projects a little more seriously lately and to motivate myself decided it was time to replace my old, clunky college laptop. I've had it up to my neck with Microsoft and couldn't bear the thought of wiping an expensive operating system (that I paid for) in favor of some trendy Open-Source thing like Ubuntu, so I put my money where my mouth is. $1100 later (and picking it up from a Best Buy in the next state to save a little on taxes), I'm the proud owner of a brand new MacBook. I drank the proverbial kool-aid.

Anyway, because I get nervous when things are in a state of disarray and the folks at Apple have spent so much time ensuring this machine is beautiful inside and out, I don't want to start blindly installing software and making a mess of my investment (thats what you call things you shouldn't have spent money on but did to convince yourself it wasn't a mistake) from the outset. You know, the usual suspects: git, Python 3, R, RStudio, TensorFlow, etc. 

As an armchair economist, I also appreciate how "the cloud" (here I just mean Amazon Web Services) creates beaucoup consumer surplus by allowing compute resources to be used more efficiently much like Uber does in the market for shared vehicles/drivers. Many of you are probably becoming uneasy as you think back to the mandatory Supply and Demand classes you had to take to graduate college, so I'll get to the point. AWS makes it easy for schmucks like me to get access to lots of processing power and cheaply, while also hosting on a centralized platform that makes it ideal for hosting web apps and services.

So whats the point? Doing data science on your local machine is convenient, but not scalable. What a lot of people do is develop code locally, maybe on a smaller sample of data (if using data at all), and then push that code up to some version of a cloud (be it AWS, Microsoft Azure, their company's internal servers). The problem is that code often has dependencies that you don't even know or think about. Everybody loves a good GCC or glibc error amirite? So that solution only really works if you get lucky or somehow ensure that the code is running in identical environments on your local machine and the cloud machine.

Enter Docker...**then talk about docker**

Wait so what was all that shit about the new computer? Docker actually solves that problem too. Now all my data science libraries and software can live in a little container that I can move around with me if I get a new computer, and isn't cluttering up the expensive and elegant MacOS that came with my MacBook.

# Getting started with Docker

* Get Docker CE (Community Edition): https://www.docker.com/community-edition
* 