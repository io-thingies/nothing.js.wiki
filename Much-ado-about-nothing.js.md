<img src="https://github.com/mostlyjs/nothing.js/raw/master/images/nothing-sm.png" align="right"  alt="nothing.js" />

# The Basics

We're looking here at some of the questions that started our journey that lead to nothing and the observations we have made so far.

# The Object Oriented Razzmatazz

It's time to get serious. We start with the question: `what is an object?` Two answers stare back.

The first entry in the dictionary tells us an object is :
> a thing that you can see or touch but that is not usually a living animal, plant, or person
>
> [Cambridge Dictionaries Online](http://dictionary.cambridge.org/dictionary/british/object)

That's what we, in ordinary language are inclined to call objects. Sometimes. So - a walk in the park, the number 7, a smile or a memory - you're no objects to us. Not quite. But not all is lost.

The second answer is pretty full of itself, and expands on the concept of object as one of the most general concepts we have ever come up with; it would be hard to define it in more general terms (a term being a more than worthy contender though). **An object is basically anything the mind can imagine.** Between these two definitions of what an object is, and "whatever its precise significance, the latter is plainly the more general use," [this Stanford Encyclopedia of Philosophy page](http://plato.stanford.edu/entries/object/) tells us during its introduction to an extensive and exhaustive analysis of what and how we think about objects, including a much needed historical perspective.

But to understand what an object really is, we need to try something different and ask ourselves: **what is not an object?** Obviously everything is an object according to the second definition, so lets focus on the first one first.

<img src="https://github.com/mostlyjs/nothing.js/raw/master/images/wellBeing.png" width="240" align="right"  alt="" />

Lets take the example of the book in front of me (shown in an image to the right). This is a beautiful, but heavy book. According to our first definition this book is an object. Good.

But when it comes to talk about "Well being" as a book it's probably safe to agree we're using an abstraction to classify actual book objects of this type that exist in libraries and people's houses. And not only that but any book from my shelf I can think of right now is arguably still an abstraction even if it might serve a group of 1, since 1 might possibly not be the actual number of objects under the abstraction I'm thinking of. Zero tends to happen quite often lately, simply because my memory is not what it used to be. But the fact that we will press on and call something we don't experience at present time an object, but based on the memory of a real perception we had in the past, serves to show how confusing the whole thing can be.

> How do we represent objects on computers ?

How about the image shown earlier on this page ? Is it an object? Mmm..yeah, fine! So then, not only real things we experience but information can be referred to as objects? Well, not that fast. I don't think that the image file residing on the server, or the information being transferred to the browser's memory are objects. Based on the first definition I tend to see the information as an abstraction that can take many forms and it is only when we're able to consume it directly through our senses that it becomes an object.

But enough of this! Lets get to the crux of the matter - what programmers think of when they say objects ?

For computer programs the need to simulate the real world in detail is rarely required. What computer programmers do while designing the programs, is finding the best, most optimized abstraction that will suffice in describing the reality in terms of the features desired.

In this designing phase some real world objects might find their place in the various layers of the program's reality but more often than not the real objects will be referred by an abstraction that will either eventually materialize in the system into a digital object or will simply be counting the potential real objects related to this abstraction.

And this is where some of the confusion appears. If we are to consider the first definition, the objects the programs create should be strictly those that the user can experience directly. If the second definition is to be considered everything should be an object. But in reality neither of these actually happen. Mostly because the reality the programmer is trying to describe is one determined by its requirements and so a highly abstract of our day to day experience. To distinguish between various non-object abstractions (types) that exist in real life some are designed(at design time) into the program as static types, sometimes called classes while others receive a more dynamic treatment and get called objects(created at run-time). They're not real objects but the dynamic nature we've decided to assign to them and/or the end-of-the-chain perception got us to call them something else. Given this distinction appeared a very long time ago, historically and from a performance POV we have to say that it does makes sense to honour it.

But. Programmers are, like everyone else, creatures of habit. Teach them to cut a tree and they will find the many and the best ways of mastering the art of it. Every imaginable scenario will be analyzed and revisited over time in the spirit of critical thinking as a force of nature. But what we sometimes fail to do is take a few steps back to zoom out, notice the landscape and ask ourselves: "Should we keep on cutting the forest? Can't we, at this point just build the damn reports based on a simulation? And isn't a report just that - a reality our minds insert into the warmy chaos ? Wouldn't that be better? More interesting?"

Most of the basis of the way we program have been set half a century ago. Limited by the poor resources of the computers of the time the programmers focused on efficiency. So should we have different design goals Should we rid our programs of the artefacts that came out of those design optimizations? Things evolve over time and now we have this distinction between program classes and objects, or type and value deeply ingrained in our minds. And it's not that there's no such distinction to be made, but rather that these design decisions are made ad-hoc based on where the requirements seem to indicate the abstraction should be set. Working with agile projects it's not rare to see that a slight change in the requirements would either promote an program object to a class or the opposite. However this shifting of whether something is an program object or a class carries deep implications for the program. And this is where we beg to differ: it shouldn't. Not only that but the whole class-type distinction seems convoluted for many cases. Instead, for these situation we propose a type-entity to replace the existing paradigm. We call this for lack of a better term - **Simple Type Oriented Programming**!

For more information on **Simple Type Oriented Programming** check our other project: [Recondite.js](https://github.com/mostlyjs/recondite.js).