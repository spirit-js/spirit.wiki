This page shows scheduled changes for the next upcoming minor release of spirit and next major release. Changes are not guaranteed they are only scheduled.

The next major (v1.0.0) is considered to be far down the road, v1.0.0 is not meant to mark a stability milestone, but it's considered to mark the completion of _major_ changes / features that are planned but have yet to be started (listed below).

## Upcoming Release (v0.2.0)
- [x] API has underwent minor changes:
  - `spirit.is_promise` is still there, but no longer covered under docs (considered internal api)
  - _All_ API under `spirit.node.utils` is now considered internal, they are still documented however
  - `spirit.node.is_Response` has moved to `spirit.node.utils.is_Response`

The reason for the change is to slim down the public API to only the essentials. The functions affected were all utility functions (and simple in functionality) and mostly used internally, but was and still is provided as a convenience.

- [x] `**` spirit.node.adapter initialized middlewares on every request, this wasn't intended, it's been changed.

- [x] `**` spirit.compose didn't pass arguments (other than the first) along to the next middleware, this wasn't intended, it's been changed.

- [ ] `spirit.node.middlewares` are moved out into it's own repository.

- [ ] New module for bootstrapping common middleware, instead of pulling in 3, 4, 5 middleware all the time, just pull in one which sets it all up.

- [ ] spirit now has a verbose internal logger / debugger (off by default).

`**` These changes are not considered a bug as all previous versions supported this, so no patch for v0.1.x. Instead it's considered a breaking change and added to v0.2.0.

Other official spirit libraries are updated to support this release (they are scheduled to be released after this spirit release):
- spirit-router -> v0.2.x
- spirit-express

## Beyond (v1.0.0)
There is no timeline for v1.0.0 as a whole or any specific feature listed below. As the specific feature matures, they will be bumped into the next minor release of spirit. v1.0.0 marks that most or all features are completed.

- [ ] [node] adapter has http2 support
- [ ] [node] ETag generating middleware for http
- [ ] [node] have helpers in place for dealing with partial requests / responses
- [ ] Central place for all resources (website)
- [ ] Full text guide and video guide
- [ ] Developer, GUI debugger tool for (spirit on node.js)
- [ ] spirit runs in the browser! Currently you can server render code meant for the browser, but this will mark spirit itself running in the browser. Routes are isomorphic (via spirit-router) since they are just normal javascript functions and can be used in both browser / node.js, so we are 50% there, but with this, spirit itself will also do the same and provide a complete isomorphic solution. It _should_ integrate with already known tools (react, redux) but _not_ be tied into them.


