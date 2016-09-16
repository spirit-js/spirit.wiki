This page shows scheduled changes for the next upcoming minor release of spirit and next major release. Changes are not guaranteed they are only scheduled.

## Upcoming Release (v0.3.0)
- [x] spirit.node.adapter now has a fail-safe for not setting Content-Length headers. Instead of always needing to set a Content-Length, it is ok now to _not_ set it and let the adapter figure it out (recommended). If you need to override this behavior, then set the desirable Content-Length which will be kept intact.

## Beyond (Future changes)
There is no timeline for these changes as a whole or specific feature listed below. As the specific feature matures, they will be bumped into the next minor release of spirit. v1.0.0 marks that most or all features are completed.

- [ ] spirit-router 'define' is context aware, that is, the url path matching done by define can support string keyword patterns:
```js
const route = require("spirit-router")
route.define("/albums/:id", [
  route.get("/", ["id"], get_album),
  route.post("/", ["id"], create_album),
  route.delete("/", ["id"], delete_album)
])
```
- [ ] spirit now has a verbose internal logger / debugger (off by default).
- [ ] [node] adapter has http2 support
- [ ] [node] ETag generating middleware for http
- [ ] [node] have helpers in place for dealing with partial requests / responses
- [ ] Video guide (that coincides with the text guide)
- [ ] Developer, GUI debugger tool for (spirit on node.js)
- [ ] spirit runs in the browser! Currently you can server render code meant for the browser, but this will mark spirit itself running in the browser. Routes are isomorphic (via spirit-router) since they are just normal javascript functions and can be used in both browser / node.js, so we are 50% there, but with this, spirit itself will also do the same and provide a complete isomorphic solution. It _should_ integrate with already known tools (react, redux) but _not_ be tied into them.


