---
author: ["Moritz Althaus"]
title: "Hexagonal FastAPI"
date: "2024-12-29"
summary: "Writing async web servers in Python is easy. Doing it in a maintainable, test-driven way is not. But hexagonal architecture is here to help."
categories: ["themes", "syntax"]
series: ["Themes Guide"]
ShowToc: false
cover:
  image: images/hexagonal.webp
  caption: "Hexagonal Architecture"
TocOpen: true
---

Writing applications in Python is easy. Even writing an `async` capable Python web server is easy. No need to think about ownership of data or the actual concurrency model. Or so it seams. The abstraction model of modern `FastAPI` starts leaking at some point. And then you notice that you should have taken the time to think about ownership and concurrency. I've seen a lot of `FastAPI` code like this:

```python
@router.get("/")
async def foo(name: str):
	# some long running sync function with blocking IO, e.g
	response = requests.get("http://www.some-other-service.com?name=name")
	return response.json()["key"]
```

Someone made `foo` async at some point for it to run faster. After all, `FastApi` tops many of the Python benchmarks exactly because it supports `async` endpoints, right? 