# API

Greasy Fork provides a read-only API for integrations.

Examples:

- Users: [JSON](https://greasyfork.org/en/users/1-jasonbarnabe.json) or [JSONP](https://greasyfork.org/en/users/1-jasonbarnabe.jsonp)
- Scripts: [JSON](https://greasyfork.org/scripts/1.json) or [JSONP](https://greasyfork.org/scripts/1.jsonp)
- Script list: [JSON](https://greasyfork.org/scripts.json) or [JSONP](https://greasyfork.org/scripts.jsonp) — results are paginated
- Script count: [JSON](https://greasyfork.org/scripts.json?meta=1)
- Script counts by site: [JSON](https://greasyfork.org/en/scripts/by-site.json)

JSONP requests can use the `callback` parameter to specify the callback function name.

