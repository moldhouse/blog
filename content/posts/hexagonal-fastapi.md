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

Writing web servers in Python is easy. We all know the flow: Spin up a `FastAPI` server, hack together some handler code, and off we go. For simple request-based workflows, this works just fine. But here is the twist: Python applications can become more complex than your typical tutorial. And then you are on your own to manage the complexity and keep your code maintainable. 

What if you have some state you want to keep track of that lives longer than the scope of one request and potentially even wants to be managed periodically? Have you ever found yourself in a situation where you were only able to test your code while having a database running? Where it became hard to debug any bugs as your entire test suite was tested on your API?

Even in Python, failing to dedicate the time to think about ownership and concurrency will bite you in the nail and slow down your development speed significantly. The good news is that solutions exist to your problem. **Hexagonal architecture** is one of them. Think you don't need that fancy stuff? See if your opinion changes after the next chapters. To see how easy it is to get into trouble, we will start with a concrete example.

### 1. A Rough Start

We are running local inference (think `Ollama` or `vLLM`) on one of our servers. To speed things up, we want our worker to always receive batches of 8 requests. A small service is needed that accumulates the requests and triggers the worker for the completion. Furthermore, it should store token usage per user in a database. Here is the solution we came up with late at night:

```python
from fastapi import APIRouter, BackgroundTasks, FastAPI, Response, APIRouter
from pydantic import BaseModel


app = FastAPI()
router = APIRouter()

engine = create_engine("postgresql+psycopg2://me@localhost/mydb", pool_size=5)


class CompletionRequest(BaseModel):
	prompt: str
	# skip auth for now and assume we get some user_id per request
	user_id: int
	

@router.post("/completion")
async def post_job(completion: ComletionRequest):
	# vllm running locally exposed via http
	data = {"prompts": [completion.prompt]}
	url = "http://localhost:8000/generate"
	response = requests.post(url, json=data)["completions"].json()[0]
	tokens = response["tokens"]["total_tokens"]

	query = "INSERT INTO completions VALUES (:user_id, :tokens)"
	with engine.connect() as conn:
		conn.execute(query, {"user_id": user_id, "tokens": tokens})
	return response["text"]


app.include_router(router)
```

Doesn't look too bad? Except maybe now some questions pop up:

How can we send the requests in batches to the worker? How can we test the endpoint without running `vLLM`? How can we test it without a running database? 

It seems that the external dependencies are a bit too tightly coupled. No interfaces to hide them behind which we could mock out at test time. All the logic is written in the `HTTP` handler function. The application is equivalent to the web server.

But what if the web server would only be an implementation detail of our application? If it would only be a particular decision on how to offer the interface of our application to the user, which we could change at any point?

Let us restart from scratch and see how hexagonal architecture helps us.

### 2. The Wiring

So how do we start? Normally, I'd advocate to get started with the heart of our application, our domain and business logic. For our example, that is the scheduler which batches the requests. It will be a fun little dive into `async` Python. But to not get hung up in all these exciting details, we start with a look at how everything is wired together. 

We don't have the scheduler yet, but we can already write the interface that it should offer. Given a prompt, it will return the completion and the number of tokens used.

```python
class CompletionResponse(NamedTuple):
	completion: str
	tokens: int


class CompletionRequest(BaseModel):
    prompt: str
    user_id: int


class SchedulerApi(Protocol):
    async def complete(self, request: CompletionRequest) -> CompletionResponse: ...
```

We introduce a new class, the `Shell`, which purpose is to offer the scheduler interface via `HTTP`. Internally, it runs a `FastAPI` app, but this is an implementation detail fully encapsulated inside the `Shell`. Wondering about the name? A shell typically is a way to provide a user access to your system. The `Shell` takes a reference to the some `SchedulerApi` and an `AppConfig` and serves an [ASGI](https://asgi.readthedocs.io/en/latest/) compatible application:

```python
# shell.py
from uvicorn import Config, Server


class AppConfig(NamedTuple):
	host: str
    port: int

	@classmethod
	def from_env():
		# load the config from the environment
		...


class Shell:
    """Provide user access to the scheduler."""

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

This `ASGI` compatible application is built in `build_app`:

```python
# shell.py
from contextlib import asynccontextmanager
from fastapi import FastApi


def build_app(scheduler: SchedulerApi) -> FastAPI:
    @asynccontextmanager
    async def lifespan(app: FastAPI) -> AsyncIterator[dict]:
        yield {"scheduler": scheduler}

    return FastAPI(lifespan=lifespan)
```

Here, we create a new `FastAPI` instance and put the scheduler into its lifetime state. The [ASGI specification](https://asgi.readthedocs.io/en/latest/specs/lifespan.html#lifespan-state) defines `lifespan.state` as

> An empty namespace where the application can persist state to be used when handling subsequent requests. The server will ensure that a _shallow copy_ of the namespace is passed into each subsequent request/response call into the application.

This allows us to make the state available to requests while being generic about what we put in there. We have to define an extractor

```python
def with_scheduler(request: Request) -> SchedulerApi:
    return request.state.scheduler
```

which can then be requested with dependency injection:

```python
# shell.py
from pydantic import BaseModel
from fastapi import Depends


class CompletionRequest(BaseModel):
	prompt: str
	# skip auth for now and assume we get some user_id per request
	user_id: int


async def complete(
    request: CompletionRequest, scheduler: SchedulerApi = Depends(with_scheduler)
) -> str:
	# handle incoming completion requests
    response = await scheduler.complete(request)
    return response.completion
```

You might have already spotted it: We still need to add the routes to our app.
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

Now that everything is wired up, let's have a look at the tests that we used to drive this design. And guess what? We have already won the testing game. We don't need an actual scheduler to test any of our routes, but can just use a mock implementation:

```python
# shell_test.py

from fastapi.testclient import TestClient
from src.scheduler import SchedulerApi
from src.shell import build_app


class SpyScheduler(SchedulerApi):
	"""Keep track of any incoming completion requests"""
    def __init__(self) -> None:
        self.requests: list[CompletionRequest] = []

    async def complete(self, request: CompletionRequest) -> CompletionResponse:
        self.requests.append(prompt)
        return CompletionResponse(completion=prompt, tokens=len(prompt))


def test_complete():
    # Given an app with a spy scheduler
    scheduler = SpyScheduler()
    app = build_app(scheduler)

    # When we call the jobs route
    with TestClient(app) as client:
	    body = {"prompt": "hello", "user_id": 1}
        response = client.post("/complete", json=body)

    # Then we get a 200 response and the scheduler has been called
    assert response.status_code == 200
    assert response.json() == "hello"
    assert len(scheduler.requests) == 1
```

No matter how complicated our domain logic becomes, our `HTTP` tests do not care as we have mocked out the scheduler. Yes, `FastAPI` provides some [convenience helpers](https://fastapi.tiangolo.com/advanced/testing-dependencies/#use-the-appdependency_overrides-attribute) to override injected dependencies, but we are fully self-contained. And because we are using `lifespan.state` which is part of the `ASGI` interface, we are less dependent on `FastAPI` in case we ever need to switch frameworks.

### 3. Owning the Event Loop

So how do we run this? We plug all of this together in the `Application`. Why? We are again jumping ahead here, but the `Scheduler` will have its own run method. We want to run both, `Scheduler` and `Shell` as cooperative tasks in the same event loop:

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

Similar to `asyncio.gather`, a [task group](https://docs.python.org/3/library/asyncio-task.html#asyncio.TaskGroup) runs multiple task at the same time. But it also takes care of cancelling the other tasks when one of them raises an error.

Have you ever found it difficult to add periodically running tasks to your `FastAPI` application? Owning the event loop also makes this trivially easy: Add another task.

Now that we have done all the bootstrapping our main function becomes quite simple. It's purpose is to load the config and run the app:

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

Let's recap: Normally, I would have suggested starting with the heart of our hexagon, the scheduler itself. This is the "business logic" we write and where we want to create something new. However, to first give you an overview of the wiring, we started with one of our adapters, the `Shell`. 

But now, the time has come, for a small dive into `async` Python.
### 4. Finally, the Domain

We have arrived at the heart of our application. Remember the interface for the `Scheduler` which we already introduced?

```python
from typing import NamedTuple, Protocol
from pydantic import BaseModel


class CompletionRequest(BaseModel):
    prompt: str
    user_id: int


class CompletionResponse(NamedTuple):
    completion: str
    tokens: int


class SchedulerApi(Protocol):
	    async def complete(self, request: CompletionRequest) -> CompletionResponse: ...
```

Before starting to work on the `Scheduler`, we'll write down the interfaces that to the actual inference worker, which we will call the `WorkerApi`. It's very similar to the scheduler interface, but takes a batch of prompts and returns a batch of completions:

```python
class WorkerApi(Protocol):
    """A worker that can complete prompts.

    Might be an `Ollama` or `vLLM` process on the same machine.
    Invocation could be over HTTP.
    """

    async def complete(self, prompts: list[str]) -> list[CompletionResponse]: ...
```

Now we turn to the `Scheduler`. It collects requests and, once it has collected a batch, sends them to the worker.

To make our tests green, we start of with a simple implementation that just forwards each individual request directly to the worker:

```python
class Scheduler(SchedulerApi):
    """Batch completion jobs and send them to a worker."""

    def __init__(self, worker: WorkerApi) -> None:
        self.worker = worker

    async def complete(self, prompt: str) -> CompletionResponse:
        return self.worker.complete([prompt])[0]
```

Notice how we can already set up a `SpyWorker` that offers the `WorkerApi` and test the scheduler?

```python
# test_scheduler.py
import asyncio


class SpyWorker(WorkerApi):
    """Stub worker implementation that returns the prompt as the completion."""
    def __init__(self):
	    self.counter = 0

    async def complete(self, prompts: list[str]) -> list[CompletionResponse]:
	    self.counter += 1
        return [CompletionResponse(prompt, len(prompt)) for prompt in prompts]
	

async def test_scheduler_completes():
	# Given a running scheduler
	worker = SpyWorker
	scheduler = Scheduler(worker)
	loop = asyncio.get_event_loop()
    task = loop.create_task(scheduler.run())

	# When doing 8 completion request
	result = await asyncio.gather([scheduler.complete("Hi") for _ in range(8)])
	
	# Then the prompt is returned, and the scheduler has only been called once
	result[0].completion == "Hi"
	assert worker.counter == 1
```

However, the tests fail as the worker has been called eight times. If we want the `Scheduler` to send batches of say eight requests to the worker, we need to adapt our code. We append each incoming request to an internal list. The `run` method continuously checks if we have accumulated eight requests and then forwards them.

```python
class Scheduler(SchedulerApi):
	"""Batch completion jobs and send them to a worker."""
	BATCH_SIZE = 8

    def __init__(self, worker: WorkerApi) -> None:
        self.incoming: list[str] = []
        self.worker = worker

    async def complete(self, prompt: str) -> CompletionResponse:
        self.incoming.append(prompt)
	
    async def run():
	     while True:
		     if len(self.incoming) == self.BATCH_SIZE:
			     await self.worker.complete(self.incoming)
			     self.incoming = []
```

Surely enough, our tests are now failing. 

There are **two** things wrong with our implementation: First, we need a way to send the results back to the caller. And second, the scheduler should only be woken up once a new request is coming in. Otherwise the while loop will burn up all of our CPU and will never yield to other tasks.

The first problem is solved by using the `asyncio.Future` class. It represents the result of a computation that can be awaited. We introduce an internal `CompletionTask`, which holds a future allowing the scheduler to respond:

```python
class CompletionTask(NamedTuple):
    prompt: str
    future: Future[CompletionResponse]


class Scheduler(SchedulerApi):
	"""Batch completion jobs and send them to a worker."""
	BATCH_SIZE = 8
	
    def __init__(self, worker: WorkerApi) -> None:
        self.incoming: list[CompletionTask] = []
        self.worker = worker
        
    async def complete(self, prompt: str) -> CompletionResponse:
        future: Future[WorkerResponse] = Future()
        self.incoming.append(CompletionTask(prompt, future))
        return await future

	async def run():
		while True:
			if len(self.incoming) == self.BATCH_SIZE:
				prompts = [task.prompt for task in self.incoming]
				futures = [task.future for t in self.incoming]
		        results = await self.worker.complete(prompts)
		        for future, result in zip(futures, results):
		            future.set_result(result)
		        
		        self.incoming = []
```

That's a lot better. We use the future to communicate the result back to the caller. Now to the second problem. We need an `async` way to tell `scheduler.run` once a new request has been made. For this, we can use `asyncio.Queue`:

```python
from asyncio import Future, Queue


class Scheduler(SchedulerApi):
	"""Batch completion jobs and send them to a worker."""
	BATCH_SIZE = 8
	
    def __init__(self, worker: WorkerApi) -> None:
        self.incoming: Queue[CompletionTask] = Queue()
        self.scheduled: list[CompletionTask] = []
        self.worker = worker
        
    async def complete(self, prompt: str) -> CompletionResponse:
        future: Future[WorkerResponse] = Future()
        self.incoming.append(CompletionTask(prompt, future))
        return await future

	async def run():
		while True:
			task = await self.incoming.get()
			self.scheduled.append(task)
			if len(self.scheduled) == self.BATCH_SIZE:
				prompts = [task.prompt for task in self.incoming]
				futures = [task.future for t in self.incoming]
		        results = await self.worker.complete(prompts)
		        for future, result in zip(futures, results):
		            future.set_result(result)
		        
		        self.scheduled = []
```

Now, the scheduler only gets woken up once a new request comes in. But we created an additional problem. If we have a worker that hangs forever (the great thing is that we can test with a `SaboteurWorker`), we block the entire loop of the scheduler. We need to adapt our run method to not wait for the result of the worker: 

```python
async def run():
	while True:
		task = await self.incoming.get()
		self.scheduled.append(task)
		if len(self.scheduled) == self.BATCH_SIZE:
			asyncio.create_task(self.complete_batch(self.incoming))
			self.scheduled = []
		    
async def complete_batch(self, tasks: list[CompletionTask]) -> None:
    """Complete a batch of tasks and send the result to the caller."""
    results = await self.worker.complete([t.prompt for t in tasks])
    for task, result in zip(tasks, results):
        task.future.set_result(result)
```

Great. With just a few lines, we have updated the scheduler to run in the background, collect requests, send them to a worker, and give the results back.

But of course, life is more complicated. We don't want clients to work forever in case no one else makes a request. So we need a timeout after which a completion to the worker is always scheduled. We introduce a `next_run` variable, which keeps track of the time of the next run. When receiving a task and no tasks are scheduled yet, we set the timeout as the current time plus some wait interval.

There are now two cases where we schedule a run. In case we have reached our batch limit, or if one request has been waiting for at least `max_wait_time`.

```python
async def run():
    loop = asyncio.get_running_loop()
    self.next_run = sys.maxsize

    while True:
        try:
            async with asyncio.timeout_at(self.next_run):
                task = await self.incoming.get()

			if len(self.scheduled) == 0:
                self.next_run = loop.time() + self.MAX_WAIT_TIME
            self.scheduled.append(task)
        except asyncio.TimeoutError:
            pass

        if len(self.scheduled) == self.BATCH_SIZE or loop.time() >= self.next_run:
            self.worker_tasks.append(
                asyncio.create_task(self.complete_batch(self.scheduled))
            )
            self.scheduled = []
            self.next_run = sys.maxsize
```

There are other possibilities on how to implement this. Instead of introducing `next_run`, we might also just always break every `100 ms` and check how long all scheduled requests have been waiting.

### 5. The Repository Pattern

As a last exercise, we want to store the token usage per user in a database. Unsurprisingly, we again start thinking about the interface that the database should offer:

```python
class Repository(Protocol):
    async def store_token_usage(self, user_id: int, tokens: int) -> None: ...
```

We update the scheduler to take in a repository on initialisation and to store token usage when receiving the results from the worker. 

```python
class Scheduler(SchedulerApi):
    """Batch completion jobs and send them to a worker."""

    def __init__(self, worker: WorkerApi, repository: Repository) -> None:
        self.worker = worker
        self.repository = repository
        ...

	async def complete_batch(self, tasks: list[CompletionTask]) -> None:
        results = await self.worker.complete([task.request.prompt for task in tasks])
        for task, result in zip(tasks, results):
            task.future.set_result(result)
            await self.repository.store_token_usage(task.request.user_id, result.tokens)
```

Later, we might optimize this code to only make one database request per worker call. But this change is already enough such we can test that the repository has been called:

```python
class SpyRepository(Repository):
	def __init__():
		self.inserts = []

    async def store_token_usage(self, user_id: int, tokens: int) -> None:
        self.inserts.append((user_id, tokens))


def test_repository_is_called():
	# Given a scheduler with a SpyRepository
	repository = SpyRepository()
	scheduler = Scheduler(repository=repository, ...)
	
	loop = asyncio.get_event_loop()
	loop.run_task(scheduler.run())

    # When a completion is requested
    request = CompletionRequest(prompt="prompt", user_id=1)
    await scheduler.complete(request)

	# Then the repository has been invoked
	assert repository.inserts == [(1, len("prompt"))]
	
```

In production, we would probably use a `postgres` database and introduce a repository that owns the connection pool:

```python
from sqlalchemy.ext.asyncio import create_async_engine


class PostgresRepository(Repository):
    def __init__(self) -> None:
        self.engine = create_async_engine("connection_string", pool_size=5)

    async def store_token_usage(self, user_id: int, tokens: int) -> None:
        async with self.engine.begin() as connection:
	        stmt = "INSERT INTO token_usage (user_id, tokens) VALUES ($1, $2)"
            await connection.execute(stmt, user_id, tokens)
```

Note that compared to the very initial version, the connection pool now is not a global variable, but stored as a member variable in the `PostgresRepository`. We can test the `Scheduler` and the `Shell` with stub repositories in our tests, and only introduce the `postgres` when wiring everything up in the `Application`:

```python
class Application:
    async def run(self) -> None:
        async with asyncio.TaskGroup() as tg:
            worker = Worker()
            repository = PostgresRepository()

            self.scheduler = Scheduler(worker, repository)
            self.shell = Shell(self.config, self.scheduler)

            tg.create_task(self.scheduler.run())
            tg.create_task(self.shell.run())
```

You can find the full code for this tutorial here: www.github.com/moldhouse/hexagonal-fastapi 