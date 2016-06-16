## spirit's design philosophy, and how it differs from Express

I want to say beforehand that any points I mention below about Express is not criticism. I have respect for the work and design put into Express especially so when it was first released years ago. In order to explain why spirit was created, I have to point out the difference and why change was needed.

#### Everything is a middleware

In Express _everything_ is a middleware, that is they are a function with the signature (req, res, next), the next being optional. Everything, even routes, there is no clear boundaries between middlewares and routes.

For example in this code of Express:
```js
app.use(function(req, res, next) {
  next();
});

app.use('/admin', function(req, res, next) {
  next();
});

app.get('/', function (req, res) {
  res.send('Hello World!');
});

var middleware = function(req, res, next) { 
  next(); 
}

app.post('/login', middleware, function(req, res) {
  res.send('Welcome');
});
```

These are all middleware, and some also are actually routed. To me, this mixing of routes and middleware can be confusing, especially given that the above code can be re-written different ways and appear to route / executed the same as the above. I would argue that Express does not really have middleware, but plugins, and the whole architecture revolves around plugging different pieces together. 

When there is not a clear separation between middleware and routes, you end up with everything having to take a `req` and `res` object, mutating it as it moves along, with no clear understanding of who handles the request and sends a response except for the fact you do not call `next()`.

This signature of `(req, res, next)` makes it very difficult to test. As you will need mock these big objects, and also mock all the custom changes on `req` and `res` that were done along the way. And not every response from Express tests in a similar manner.

It also makes them hard to be __re-usable__ outside of anything that understands Express. Unless the actual code gets refactored out and wrapped to fit Express.

#### from Express to spirit, abstracting away HTTP

To me, http can be thought of simply as a function that takes a request, and returns a response. Now of course it's more involved than that, there are different requests, that demand different responses. 

That is the role of a router, it maps different requests to the right route that knows how to respond. 

So what about middleware? Middleware to me means something different than in Express. Middleware are generic functions that sit in the middle of 2 points. It's role is more passive compared to Express, it's purpose is to transform data flowing through it.

Having clearer define roles allows for better understanding of the process, which leads to better abstractions. If there is a "request middleware" and "response middleware", and their job is to transform the input and output to a route handler, then our route handler can return whatever we decide for it to return. It can accept whatever we decide for it to accept.

It no longer is bound to a `req` and `res` object, since we now have an abstraction in place. So then __why not simply just have route handlers be normal javascript functions__?
```js
function(name) {
  return "Hi, " + name;
}
```
If we control both endpoints of the function, why not just accept a function like this? This makes testing a route _incredibly easier_. No more mocking a `req` and `res` object. This also makes __re-using__ our route handler easier for other projects that have nothing to do with http. It also makes reading and understand it easier with no tie-in to a proprietary way of doing things.

But there is a challenge, async. In order to accept returning javascript function, there needs to be a way to deal async.

#### Promises

Promises enables the ability for functions to return in every situation. And give up on having callbacks entirely. You get the bonus of better readability over callbacks, and better error handling, and in my opinion, better readability. And also still maintains testability over dealing with a `res` object.

#### Best of both worlds

Being able to re-use code is a core design principle. Giving up all those Express related modules is a high cost. Having to write alternative ones for spirit to be viable can be climbing a mountain. So being able to accept Express middleware as "request middleware" in spirit was definitely important from the beginning.

However the other core design principles of spirit are still in effect. Out of the box spirit works with almost any Express middleware __unless__ it goes against the policy of not mixing routes (handler) and middlewares to be same. It makes no sense to me why a "middleware" should handle the response, other times it'll transform the `req` and `res` objects, other times it'll do both. Sometimes it might redirect, sometimes it might send a 200 OK. Unfortunately there exists such Express middlewares. Even though they are not supported out of the box, there are still ways to make them compatible with spirit.

Having Express compatibility meant there were other design decision I could not make though.

For users of Ring and Compojure (from clojure) if some of spirit seems familiar to you except in the context of javascript, then you are right on. spirit is _basically_ ring & compojure adapted to fit javascript with compatibility for Express middlewares.

Also as a side effect of writing spirit from scratch and choosing different choices than Express, it is able to be faster (in terms of requests per second, and latency per request).








