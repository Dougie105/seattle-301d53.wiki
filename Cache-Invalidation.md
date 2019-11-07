Let’s say we want to run many promises to execute in parallel, and wait until all of them are ready. For instance, download several URLs in parallel and process the content when all are done. That’s what **Promise.all** is for.

If any of the promises is rejected, the promise returned by **Promise.all** immediately rejects with that error.

In case of an error, other promises are ignored. If one promise rejects, **Promise.all** immediately rejects, completely forgetting about the other ones in the list.

It's important to get your code right the first time because in many businesses there isn't much value in refactoring. Or at least, it's hard to convince stakeholders that eventually uncared for codebases will grind productivity to a halt.

Return early from functions:
Cache variables so functions can be read like sentences:
Check for Web APIs before implementing your own functionality:


Functional programming is a programming paradigm — a style of building the structure and elements of computer programs — that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data

Pure Functions
It returns the same result if given the same arguments (it is also referred as deterministic)
It does not cause any observable side effects

Filter
Given a collection, we want to filter by an attribute. The filter function expects a true or false value to determine if the element should or should not be included in the result collection.

The map method transforms a collection by applying a function to all of its elements and building a new collection from the returned values.

