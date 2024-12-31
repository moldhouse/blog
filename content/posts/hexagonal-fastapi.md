---
author: ["Moritz Althaus"]
title: "Hexagonal FastAPI"
date: "2024-12-29"
summary: "Writing async web servers in Python is easy. Doing it in a maintainable, test-driven way is not. But hexagonal architecture is here to help."
series: ["Themes Guide"]
ShowToc: false
cover:
  image: images/hexagonal.webp
TocOpen: true
---

Writing applications and web servers in Python is easy. We all know the flow: Spin up a `FastAPI` server, hack together some handler code, and off we go. But here is the twist: The abstraction model of modern `FastAPI` starts leaking as soon as your application becomes a bit more complex. For anything useful, you can not avoid the time to think about ownership and concurrency. But **hexagonal architecture** is here to help.

Don't believe me? Take this classical `FastAPI` snippet as a warning. Can you spot what is wrong with it?

```python
@router.get("/")
async def foo(name: str):
	# some long running sync function with blocking IO, e.g
	response = request.get("http://www.some-other-service.com?name=name")
	return response.json()["key"]
```

You'd be surprised to hear that this function will block the event loop of your application. If you only run one [worker](https://fastapi.tiangolo.com/deployment/server-workers/), this means your entire server is blocked until `some-other-service` has answered. If you run two workers, you will be limited to two requests at a time. If `foo` would be declared with `def`, you would be able to process 40 requests at the same time with one worker.

Why? `Async` functions get run in event-loop, while `sync` functions are run in a thread pool (of default size 40). So even if you do blocking IO in a `sync` endpoint, you don't block anyone. This means, you should only make a function `async` if you can ensure it yields every few milliseconds.

For simple request based workflows, your typical `FastAPI` server works just fine. Get a request, do a small database lookup, give out an answer. But what if you have some state you want to keep track of that lives longer than the scope of one request? That potentially even wants to get managed? Where do you put that? 

Python application can become more complex that your typical tutorial. And then you are on your own to manage the complexity and try to keep your code maintainable. Have you ever found yourself in a situation where you were only able to test your code while having a database running? Where it became hard to debug any bugs as your entire test suite was test on your api?

Well, the good news is there exist solutions to your problem. **Hexagonal architecture** most definitely is one of them and can help you keep up separation of concerns in your codebase. How? We'll find out in the next chapters.

### Anatomy of a bad Python application

To see how easy it is to get into trouble, let's jump into one example: 

We are running local inference (think `Ollama` or your own `vLLM` deployment) on one of our servers. To speed things up, we want our worker to always receive batches of 8 requests.  So we need a small service that accumulates the requests and invokes the service. Also, it should save the token usage per user in a database. We'll assume that this service runs on the same machine.

Here is the solution we came up with late at night.

```python
from fastapi import APIRouter, BackgroundTasks, FastAPI, Response
from pydantic import BaseModel
import time

app = FastAPI()

engine = create_engine("postgresql+psycopg2://me@localhost/mydb", pool_size=5)

class CompletionRequest(BaseModel):
	prompt: str
	user_id: int
	

@router.post("/completion")
async def post_job(completion: ComletionRequest):
	
	# do a http request to vllm running locally
	data = {"prompts": [completion.prompt]}
	url = "http://localhost:8000/generate"
	response = requests.post(url, json=data)["completions"].json()[0]
	tokens = response["tokens"]["total_tokens"]

	query = "INSERT INTO completions VALUES (:user_id, :tokens)"
	with engine.connect() as conn:
		conn.execute(query, {"user_id": user_id, "tokens": tokens})
	return response["text"]
```

Doesn't look to bad. Except maybe that some questions now pop up in your head. 

How can we send the requests in batches to the worker? How can I test the endpoint without running vllm? How can I test it without running database? 

Well, it seems that all the external dependencies are a bit too tightly coupled. No interfaces to hide them behind which we could mock out at test time. All the logic is written in the http handler function. The application really is equivalent to the web server. But what if the web server would only be an implementation detail of our application. It's just a particular decision on how to offer the interface of our application to the user, which we could change at some point.

We will restart from scratch and build up the application in a hexagonal way.

1. Starting with the scheduler
2. Spinning up a http server
3. Owning the event loop
4. The repository pattern

### 1. Starting with the Scheduler

So how do we start? Normally, I'd advocate to get started with the exciting stuff, the scheduler. We'll dive into `async` Python and have some fun. But to not loose track of all the details, we can pretend that we already have the interface. We'll see why we need the `run` method later on.


```python
class CompletionResponse(NamedTuple):
	completion: str
	tokens: int


class SchedulerApi(Protocol):
    async def complete(self, prompt: str) -> WorkerResponse: ...
```


### 2. Spinning up a http server

If we want to expose this via http, let's start with a `Shell` class. Wondering about the name? A shell typically is a way to provide a user access to your system.

```python
# shell.py
from uvicorn import Config, Server
from contextlib import asynccontextmanager
from fastapi import FastApi

class AppConfig(NamedTuple):
	host: str
    port: int


def build_app(scheduler: SchedulerApi) -> FastAPI:
    @asynccontextmanager
    async def lifespan(app: FastAPI) -> AsyncIterator[dict]:
        yield {"scheduler": scheduler}

    app = FastAPI(lifespan=lifespan)
    return app


class Shell:
    """Provide user access to our application."""

    def __init__(self, config: AppConfig, scheduler: SchedulerApi) -> None:
        self.config = config
        self.app = build_app(scheduler)
        self.server: Server | None = None

    async def run(self) -> None:
        config = Config(
            app=self.app,
            host=self.config.host,
            port=self.config.port,
            loop="asyncio",
            lifespan="on",
        )
        self.server = Server(config)
        await self.server.serve()

```

The `Shell` takes a reference to the some `SchedulerApi` and runs an `asgi` App. Notice how we the lifespan functions yields a dictionary? The `asgi` [specification](https://asgi.readthedocs.io/en/latest/specs/lifespan.html#lifespan-state) defines `lifespan.state` as

> An empty namespace where the application can persist state to be used when handling subsequent requests. The server will ensure that a _shallow copy_ of the namespace is passed into each subsequent request/response call into the application."

This later allows us to make the state available to requests, while being generic about what we put in there. In fact, making it available to a request is as simple as defining an extractor

```python
def scheduler(request: Request) -> SchedulerApi:
    return request.state.scheduler
```

And then requesting it with dependency injection:

```python
# shell.py
from pydantic import BaseModel
from fastapi import Depends


class CompletionBody(BaseModel):
    prompt: str


async def complete(
    body: CompletionBody, scheduler: SchedulerApi = Depends(scheduler)
) -> str:
    response = await scheduler.complete(body.prompt)
    return response.completion
```

You might have already spotted it, we still need to add the routes to our app, so let's update `build_app`:
`
```python
# shell.py
def health() -> str:
    return "ok"


def routes() -> APIRouter:
    router = APIRouter()
    router.add_api_route("/health", health)
    router.add_api_route("/complete", complete, methods=["POST"])
    return router


def build_app(scheduler: SchedulerApi) -> FastAPI:
    @asynccontextmanager
    async def lifespan(app: FastAPI) -> AsyncIterator[ShellState]:
        yield {"scheduler": scheduler}

    app = FastAPI(lifespan=lifespan)
    app.include_router(routes())
    return app
```

Guess what? We have already won the testing game. We don't need an actual scheduler to test any of our routes, but can just use a mock implementation

```python
# shell_test.py

from fastapi.testclient import TestClient
from src.scheduler import SchedulerApi
from src.shell import build_app


class SpyScheduler(SchedulerApi):
    def __init__(self) -> None:
        self.requests: list[str] = []

    async def complete(self, prompt: str) -> CompletionResponse:
        self.requests.append(prompt)
        return CompletionResponse(completion=prompt, tokens=len(prompt))


def test_complete():
    # Given an app with a spy scheduler
    scheduler = SpyScheduler()
    app = build_app(scheduler)

    # when we call the jobs route
    with TestClient(app) as client:
        response = client.post("/complete", json={"prompt": "hello"})

    # then we get a 200 response and the scheduler has been called
    assert response.status_code == 200
    assert response.json() == "hello"
    assert len(scheduler.requests) == 1
```

No matter how complicated our `scheduler` logic becomes later on, our tests do not need to care as we have mocked it out. Yes, `FastAPI` provides some [convenience helpers](https://fastapi.tiangolo.com/advanced/testing-dependencies/#use-the-appdependency_overrides-attribute) to override injected dependencies, but we are fully self-contained. And because we are using `lifespan.state` we are less dependent on `FastAPI` in case we ever need to switch frameworks.

### 3. Owning the Event Loop

So how do we actually run this? We plug all of this together in the `Application`. Why? I'm jumping ahead here, but the `scheduler` will have it's own run method. We want to own the event loop our selves. So the app runs both the scheduler and the shell in the same event loop.

```python
class App:
    """Run the scheduler and the shell."""

    def __init__(self, config: AppConfig) -> None:
        self.config = config

    async def run(self) -> None:
        async with asyncio.TaskGroup() as tg:
            self.scheduler = Scheduler()
            self.shell = Shell(self.config, self.scheduler)

            tg.create_task(self.scheduler.run())
            tg.create_task(self.shell.run())

	def shutdown(self):
		# here we would shutdown the shell and sheduler
```

We use a task group so we only finish once both of them are done. Owning the event loop also makes it trivially easy to schedule periodically running cron jobs. Which is something people struggle with in `FastAPI`. Our main function now becomes very easy. It's purpose is to load the config and run the app:

```python
import asyncio

from dotenv import load_dotenv

from src.app import App
from src.config import AppConfig


if __name__ == "__main__":
    load_dotenv()
    config = AppConfig.from_env()
    app = App(config)

    try:
        asyncio.run(app.run())
    except KeyboardInterrupt:
        app.shutdown()

```


Let's recap: Normally, I would have suggested starting with the actual heart of our hexagon, the scheduler itself. This is the "business logic" we write and where we want to create something new. Instead, we started with one of our adapters, the shell which received an interface to the heart of our application. Why? To not get buried to deep in implementation details.

But now, let's start our dive into async Python!
### 4. The actual interesting stuff

Finally, we have arrived in our domain. We already introduced the interface of the `scheduler`:

```python
from typing import NamedTuple, Protocol


class CompletionResponse(NamedTuple):
    completion: str
    tokens: int


class SchedulerApi(Protocol):
    async def complete(self, prompt: str) -> CompletionResponse: ...
```


Let's continue to think about interfaces. We introduce a  `WorkerApi` that provides us the interfaces to the actual worker. It's very similar to the scheduler interface, but takes a batch of requests and returns a batch of completions:

```python
class WorkerApi(Protocol):
    """A worker that can complete prompts.

    Might be an `Ollama` or `vLLM` process on the same machine.
    Invocation could be over HTTP.
    """

    async def complete(self, prompts: list[str]) -> list[CompletionResponse]: ...
```


So we turn to the `scheduler`. It collects requests and, once it has collected a batch, sends them to the worker.

To make our tests happy, we start of with a simple implementation that just forwards the requests to the worker:

```python
class Scheduler(SchedulerApi):
    """Batch completion jobs and send them to a worker."""

    def __init__(self, worker: WorkerApi) -> None:
        self.worker = worker

    async def complete(self, prompt: str) -> WorkerResponse:
        return self.worker.complete([prompt])[0]
```

Notice how we can already setup a `StubWorker` that offers the `WorkerApi` and test the scheduler?

Now of course, the `Scheduler` does not yet send batches to the worker. So for incoming requests, we need to collect them, store them in an internal queue and wait for 2 of them to be available.

```python
class Scheduler(SchedulerApi):
	"""Batch completion jobs and send them to a worker."""

    def __init__(self, worker: WorkerApi) -> None:
        self.incoming: list[str] = []
        self.worker = worker

    async def complete(self, prompt: str) -> WorkerResponse:
        self.incoming.append(prompt)
	
    async def run():
	     while True:
		     if len(self.incoming) == 2:
			     await self.worker.complete(self.incoming)
```

The scheduler needs a run method, and appends incoming request to an internal queue. As we are running our tests, we notice that we don't get a result. The scheduler blocks forever. 

```python
# test_scheduler.py
import asyncio


class StubWorker(WorkerApi):
    """Stub worker implementation that returns the prompt as the completion."""

    async def complete(self, prompts: list[str]) -> list[WorkerResponse]:
        return [WorkerResponse(prompt, len(prompt)) for prompt in prompts]

	

async def test_scheduler_completes():
	# Given a running scheduler
	loop = asyncio.get_event_loop()
    task = loop.create_task(scheduler.run())

	# When doing a completion request
	result = await asyncio.gather([scheduler.complete("Hi") for _ in range(2)])
	
	# Then the prompt is returned
	result[0].completion == "Hi"
```

There is two things wrong with our implementation: We need a way to send the results back to the caller. The scheduler should only be woken up once a new request is coming in. Otherwise the while loop will burn up all of our CPU.

For the first problem, the `Future` solves our problem. It represents the result of an computation that can be awaited. We introduce an internal `CompletionTask`, which holds a future allowing the scheduler to respond:

```python
class CompletionTask(NamedTuple):
    prompt: str
    future: Future[WorkerResponse]


class Scheduler(SchedulerApi):
    def __init__(self, worker: WorkerApi) -> None:
        self.incoming: list[CompletionTask] = []
        self.worker = worker
        
    async def complete(self, prompt: str) -> WorkerResponse:
        future: Future[WorkerResponse] = Future()
        self.incoming.append(CompletionTask(prompt, future))
        return await future

	async def run():
		while True:
			if len(self.incoming) == 2:
				prompts = [task.prompt for task in self.incoming]
				futures = [task.future for t in self.incoming]
		        results = await self.worker.complete(prompts)
		        for future, result in zip(futures, results):
		            future.set_result(result)
		        
		        self.incoming = []
```

That's a lot better. We use the future to communicate the result back to the caller. But we created an additional problem. If we have a worker that hangs forever (we can test this), we block the entire loop of the scheduler. So let's run it in the background. The event loop is freed. 

```python
async def run():
	while True:
		if len(self.incoming) == 2:
			asyncio.create_task(self.complete_batch(self.incoming))
			self.incoming = []
		    
async def complete_batch(self, tasks: list[CompletionTask]) -> None:
    """Complete a batch of tasks and send the result to the caller."""
    results = await self.worker.complete([t.prompt for t in tasks])
    for task, result in zip(tasks, results):
        task.future.set_result(result)
```

But we are still blocking forever with our run loop. We need a way to notify run on incoming requests:

```python
from asyncio import Future, Queue


class Scheduler(SchedulerApi):
    def __init__(self, worker: WorkerApi) -> None:
        self.incoming: Queue[CompletionTask] = Queue()
        self.scheduled: list[CompletionTask] = []
        self.worker = worker
        
    async def complete(self, prompt: str) -> WorkerResponse:
        future: Future[WorkerResponse] = Future()
        self.incoming.append(CompletionTask(prompt, future))
        return await future

	async def run():
		while True:
			task = await self.incoming.get()
			self.scheduled.append(task)
			if len(self.scheduled) == 2:
				asyncio.create_task(self.complete_batch(self.incoming))
				self.scheduled = []
```

Now, the scheduler only gets waken up once a new request comes in. But of course, life is more complicated. 