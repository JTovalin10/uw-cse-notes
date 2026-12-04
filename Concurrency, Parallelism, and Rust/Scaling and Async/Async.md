# Concurrency: Async

Guest lecture (Marcin Anforowicz). Related logistics: Homework 8 is the async server (test case due Monday, December 7th as a hard deadline; code and questions due Wednesday, December 9th).

## Challenge
- a server must reply to client requests (client sends `"Bob"`, server replies `"Hi, Bob!"`)
- 1 million clients are sending requests at the same time
- how do you program a server to handle this?

## OS threads
- one thread per client connection
- **blocking syscalls**
	- `listener.accept()`, `read_message()`, and `write_message()`
	- the OS switches the core to run other threads while a thread waits on the network
- Does this scale well to 1 million clients?
```rust
loop {
	let mut stream = listener.accept();
	thread::spawn(move || handle_connection(stream));
}

fn handle_connection(stream: TcpStream) {
	let name = stream.read_message();
	let response = format!("Hi, {name}!");
	stream.write_message(response);
}
```

### Memory usage
- each pthread has an 8 MiB **virtual** stack by default
	- 1 million threads use ~8 terabytes of **virtual** memory
- but only used pages are backed by physical pages
	- when the stack grows, a page fault maps new pages
- if each thread uses just 8 KiB of its stack
	- 1 million threads use ~8 gigabytes of physical memory
	- that is not that bad
- each thread also has a TCB and a kernel stack (16 KiB each)

![[memory usage.png]]

### Overheads
- Experiment (lecturer): each thread sleeps for 1 second, and returns
	- 10,000 threads failed: system limits such as the number of PIDs and the number of memory mappings
	- 5,000 threads worked, but spent 0.48 seconds in the kernel setting up threads, scheduling, etc.
- the kernel wasn't designed for millions of threads
	- threads are intended for compute-heavy multi-core parallelism
- How can we work around this?

## Threadpool
- reuse a fixed number of threads (see [[Concurrency, Parallelism, and Rust/Homework Projects/Threadpool|Threadpool]])
```rust
let tp = ThreadPool::new(8);
loop {
	let mut stream = listener.accept();
	tp.submit(move || handle_connection(stream));
}

fn handle_connection(stream: TcpStream) {
	let name = stream.read_message();
	let response = format!("Hi, {name}!");
	stream.write_message(response);
}
```
- problem: 8 slow clients would prevent other clients from being served
	- each of the 8 threads sits blocked in `read_message()` waiting on its slow client, and the rest of the clients wait in the work queue
- what is an alternative to threads we could try?

![[threadpool async stuff.png]]

## Coroutines
- `yield()` is fast, and runs in user space (instead of kernel space)
- we can spawn millions of coroutines
- one server thread runs many [[Concurrency, Parallelism, and Rust/Coroutines/Coroutines|coroutines]], one per client

![[Coroutines on One Thread.png]]

```cpp
while (true) {
	TcpStream* stream = accept_connection();
	spawn_coroutine(coroutine, stream);
}

void coroutine(TcpStream* stream) {
	char* name = read_message(stream);
	yield();
	char* greeting = get_greeting(name);
	write_message(stream, greeting);
}
```
- problem: `read_message()` contains a blocking syscall
	- it blocks the whole thread, preventing us from reaching `yield()`
	- so only 1 coroutine can be in `read_message()` at a time

### Two types of syscalls
- **blocking** `read()` syscall
	- returns bytes that have arrived to a file descriptor
	- if there are no bytes yet, blocks until some arrive
- **non-blocking** `read()` syscall
	- if no bytes have arrived yet, immediately returns `EWOULDBLOCK` / `EAGAIN`
	- in the meantime, our thread can handle other clients and make other `read()` calls
	- to wait until any of our `read()` calls is ready to retry, we use `epoll_wait()`
	- on retry, `read()` will return any new bytes that have arrived

## Event loops
- a single thread tracks every client as a **state machine** and reacts to whichever file descriptor is ready
- the client state machine here has two states: `Reading` and `Writing`
```rust
// Client state machine
enum Client {
	Reading(Buffer),
	Writing(Buffer),
}

let mut clients: Map<Fd, Client> = Map::new();
epoll.add(listener, EPOLLIN);

loop {
	for fd in epoll_wait(epoll) {
		if fd == listener {
			let fd = listener.accept_nonblocking();
			clients[fd] = Client::Reading(Buffer::new());
			epoll.add(fd, EPOLLIN);
			continue;
		}

		match clients[fd] {
			Client::Reading(buf) => {
				fd.read_nonblocking(buf);
				if let Some(name) = buf.complete_message() {
					clients[fd] = Client::Writing(format!("Hi, {name}!"));
					epoll.modify(fd, EPOLLOUT);
				}
			},

			Client::Writing(buf) => {
				fd.write_nonblocking(buf);
				if buf.is_empty() {
					fd.close();
				}
			}
		}
	}
}
```
- loop
	- wait for a file descriptor to become ready
	- make a non-blocking syscall on it
- this is how Nginx is written
- very tedious to write: the programmer hand-writes the state machine and the buffering
- How could we abstract this?

![[Async Event Loop.png]]

## Continuation passing style
- we write a general-purpose event loop
- we wrap it in a **runtime** (aka "executor") abstraction
- the user tells the runtime to start an operation
- the user gives the runtime a **callback** to call when the operation finishes
	- also called "callback", "continuation", or "handler"
- this is how IO was done in early JavaScript and C#
	- they later got an `async` keyword, which is syntactic sugar for this
```rust
runtime.listen(on_new_connection);
runtime.run();

fn on_new_connection(runtime, stream) {
	runtime.read_message(stream, on_message);
}

fn on_message(runtime, stream, received) {
	let response = format!("Hello, {received}!");
	runtime.write_message(stream, on_message_written);
}
```
- we use `and_then()` to chain continuations
- easier than manually writing event loops
- but still annoying
- Can we go back to coroutines?

## Async coroutines
- we introduce **async functions**
- instead of blocking the thread, these make a non-blocking syscall and yield until ready
- we are essentially implementing "blocking" in user space instead of kernel space
```cpp
// library function pseudocode
char* read_message_async(TcpStream* stream) {
	while (true) {
		ReadResult result = read_message_non_blocking(stream);
		if (result.complete) {
			return result.message;
		}
		enqueue(waiting_queue, current_routine);
		Event* event = epoll_wait();
		yield_to(event.coroutine);
		// someone scheduled us!
	}
}

void main() {
	while (true) {
		TcpStream* stream = accept_connection_async();
		spawn_coroutine(coroutine, stream);
	}
}

void coroutine(TcpStream* stream) {
	char* name = read_message_async(stream);
	char* greeting = get_greeting(name);
	write_message_async(stream, greeting);
}
```
- compared to the plain coroutine version, the user code reads like blocking code, and the event loop is hidden inside the `*_async` library functions

![[Async Coroutines.png]]

## Go goroutines
- pretty much threads, but in user space, and much lighter weight
- all "blocking" functions are actually implicitly async
- they use Unix signals to implement preemption
- for parallelism, multiple worker threads run goroutines

### Stack resizing
- How to conserve memory?
	- each coroutine starts with a small stack
- What to do on stack overflow?
	- copy the stack to a larger block on the heap
- Why not just use virtual memory like threads?
	- to avoid the overhead of setting up so many page table mappings
- What if a variable points to another variable on the stack?
	- just moving the stack would leave internal pointers dangling
	- Go's garbage collector fixes this by tracking and updating all pointers

![[Goroutine Stack Resizing.png]]

### Problems
- the garbage collector must track all pointers and update them on resize
- program hangs when the stack resizes
- stacks will usually have some unused capacity
- no easy cancellation support
	- unable to stop an arbitrary coroutine when the user clicks "cancel"
	- would need to garbage collect all stack variables and then free the stack
- Rust fixes all these with **stackless coroutines**

![[Goroutine Problems.png]]

## Stackless coroutines (Rust futures)
- a **state machine instead of a stack**: a `Future`
	- when suspended, it stores the variables needed to continue when it is scheduled again
	- one state for each possible await point
- in Rust, an `async fn` returns a compiler-generated `Future`
- a runtime (**Tokio**) runs futures concurrently
```rust
enum CompilerGeneratedFuture {
	AwaitPoint1 {
		local_variable_a: u32,
		local_reference_to_a: &u32,
		nested_future: Future1,
	},
	AwaitPoint2 {
		local_variable_b: String,
		nested_future: Future2,
	},
	Finished {
		output: i32,
	},
}
```

![[Stackless Coroutine Future.png]]

### Runtime walkthrough
- `future_a` is ready to run; `future_b` is awaiting at await point 1. The runtime lives on the thread stack.

![[Async Diagram 1 Runnable.png]]

- `poll()` runs `future_a`, so the future runs on the **runtime's stack**
- `poll()` encounters an await point that is not ready yet: it saves its variables in the future, and returns (here `future_a` now sits at await point 3)

![[Async Diagram 3 Await Not Ready.png]]

- none of the futures are ready to run now, so the runtime blocks on `epoll_wait()` waiting for a future to become ready

![[Async Diagram 5 Epoll Wait.png]]

- `epoll_wait()` returns and `future_b` is now ready to continue; `poll()` runs `future_b` until it hits another await point (point 8) and returns
- later `epoll_wait()` returns and both futures are runnable
	- we could `poll()` them one at a time
	- but Tokio has multiple runtime threads for parallelism

![[Async Diagram 8 Both Runnable.png]]

![[Async Diagram 9 Multiple Runtime Threads.png]]

```mermaid
flowchart TD
	A[runtime loop] -->|poll runnable future| B[future.poll runs on runtime stack]
	B -->|await point not ready| C[save variables in future, return Pending]
	C -->|no runnable futures| D[epoll_wait]
	D -->|fd ready| E[mark future runnable]
	E --> A
	B -->|finished| F[return Ready output]
	F --> A
```

## Async Rust programming
```rust
async fn fetch() -> i32 {
	// call another async fn
	let future = network_request();
	// yield until its return value is ready
	let response: i32 = future.await;
	return response
}

let future = fetch();
let task_handle = tokio::task::spawn(future);
```
- `async fn` immediately returns a compiler-generated future
	- one state per await point
- a future represents a return value that isn't ready yet
- a future is **inert**: it doesn't run until spawned or awaited
- `await` saves state and yields to other tasks until the future completes

### Calling a normal fn from an async fn
- Is it fine for an `async fn` to call an `fn`? Yes.
- in-between await points, `fetch()` runs normally
```rust
async fn fetch() -> i32 {
	let result = network_request().await;
	let response: i32 = negate(result);
	return response
}

fn negate(a: i32) -> i32 { -a }
```

### Compute-bound work
```rust
async fn compute_heavy() -> i64 {
	let mut sum: i64 = 0;
	for i in 1_000_000_000 {
		sum += i
	}
	sum
}
```
- Is it ok to do heavy computation in an async fn? Not really.
- async tasks in Rust are **non-preemptible**: they only yield at await points
- Tokio tries to sidestep this by running tasks on different worker threads
- but it is better to just use OS threads or threadpools for compute-bound work
- async only makes sense for IO-bound work, like spending lots of time waiting for messages to arrive over the network

### Blocking functions
- Is it fine for an `async fn` to call a blocking fn? No.
	- that would block the runtime thread, preventing it from running other tasks
- use Tokio-provided alternatives
	- Tokio has its own sleep, mutex, channel, network read, etc.
	- `await` on them will yield, allowing other tasks to be run
```rust
// bad: blocks the runtime thread
async fn wait_1_second() {
	std::thread::sleep(Duration::from_secs(1));
}

// good: yields while waiting
async fn wait_1_second() {
	tokio::time::sleep(Duration::from_secs(1)).await;
}
```

### The problem of function coloring
- in 2015 Bob Nystrom wrote *What Color is Your Function?*
	- is a function async (user-space scheduler) or blocking (kernel-space scheduler)?
- should a library expose an async or blocking API to users? Both? (discussed in class)
- what if a library has only blocking functions, but we must call it from async?
	- you could use Tokio's `spawn_blocking` to spawn it on a separate OS thread
	- but blocking in separate threads kind of defeats the purpose of async
- Go sidesteps the problem by making everything implicitly async
	- but calling external blocking C functions is still a problem

### Mutex in async code
```rust
async fn task() {
	let guard = mutex.lock().unwrap();
	println!("{guard}");
	fetch().await;
}
```
- the runtime might be multi-threaded, so we need locks when accessing shared state
- but is the example above ok? It could **deadlock**:
```rust
async fn task1() {
	let guard = mutex.lock().unwrap();
	println!("{guard}");
	// yields to task2 while holding lock
	fetch().await;
}

async fn task2() {
	// blocks instead of yielding back
	let guard = mutex.lock().unwrap();
	// might not reach this
}
```
- `task1` yields at `fetch().await` while still holding the lock; `task2` then calls the blocking `lock()` on the same runtime thread, which blocks instead of yielding back to `task1`
- fix: scope the guard so it is dropped before the await, ensuring we don't yield while holding the lock
```rust
async fn good() {
	{
		let guard = mutex.lock().unwrap();
		println!("{guard}");
	}
	fetch().await;
}
```
- what if we must hold the lock for long? Use **Tokio's Mutex**: `lock()` yields instead of blocking
```rust
async fn good() {
	// yields instead of blocking
	let guard = tokio_mutex.lock().await;
	println!("{guard}");
	fetch().await;
}
```

### Calling async from a normal fn
- Is it fine for an `fn` to call an `async fn`? Yes, it'll just return a future
	- futures are inert, and don't start running by themselves
- Is it possible for an `fn` to `await`? No
	- a future yields on `await` by returning to the runtime from its `Future::poll()` method
	- but a normal function doesn't compile to a `Future` object, so it can't yield
	- only async functions are capable of yielding on `await`
- so how do we run async from `main()`? By giving it to a runtime
	- the runtime will block until it finishes running that future
	- that future can spawn other async functions, etc.
```rust
fn main() {
	let future = async_main();
	let runtime = Runtime::new();
	runtime.block_on(future);
}

// shorter equivalent
#[tokio::main]
async fn main() {
}
```

## Async runtime pseudocode
```rust
fn runtime() {
	let mut context = Context::new(Waker::new());
	loop {
		let next_ready_future = epoll_wait(&mut context.waker);
		match next_ready_future.poll(&mut context) {
			Poll::Pending => continue,
			Poll::Ready(output) => future.notify_join_handle(output),
		}
	}
}
```
- `future.poll()`
	- advances the Future state machine until it reaches an await point that is not ready
	- sets the context so epoll wakes it when it is ready to continue
	- returns (this is how `await` "yields" back to the runtime)

### Pin
- Can a future be moved? No: it could have a pointer and variable saved (a local reference into its own saved state, as in `local_reference_to_a`)
- runtimes use `Pin` to disallow moves
	- tends to be confusing in code
- `Pin` might be replaced with a `Move` trait
	- only types that implement `Move` can be moved
	- https://github.com/rust-lang/goals/blob/main/src/2026/move-trait.md

## Cancellation
### OS thread cancellation
- Is it possible to cancel an arbitrary running OS thread? Not really.
- we could interrupt it with a Unix signal
- but it could be stopped in some weird state
	- could be holding locks
	- could have been in the middle of a write or system call
- how do we safely clean up our state?

### Rust future cancellation
- we can cancel a Future simply by **dropping** it
	- `drop` takes `self`, which guarantees `poll(&mut self)` isn't currently being called on it
	- dropping will `drop()` all its fields: easy cleanup
- easy to add timeouts!
```rust
let future = fetch();
let wrapper_future = tokio::time::timeout(DURATION, future);
let result = wrapper_future.await;
match result {
	Ok(num) => "future finished",
	Err(_timeout) => "future dropped",
}
```
- Tokio `try_join!` will cancel all other futures as soon as one returns an error
- check out related tools like `tokio::select!`
```rust
let out: Result<(i32, i32), FetchError> = tokio::try_join!(fetch1(), fetch2());
```

### Cancellation safety
- `fetch()` might not be cancellation safe
	- suppose `fetch()` receives a few bytes
	- time out: those bytes are discarded
	- the second `fetch()` receives only later bytes!
- some functions, like Tokio channel `recv()`, are cancellation safe
	- they either fully complete, or don't
	- no partial state is discarded
- Any bugs here? (yes: the retry after the first timeout loses the bytes already read)
```rust
let result = timeout(DURATION, read_message()).await;
match result {
	Ok(num) => return Ok(num),
	Err(_timeout) => .. // let's try again
};
let result = timeout(DURATION, read_message()).await;
match result {
	Ok(num) => return Ok(num),
	Err(_timeout) => return Err(TimedOutTwice),
}
```

## Async efficiency demo
```rust
#[tokio::main]
async fn main() {
	let mut handles = Vec::new();
	for _ in 0..1_000_000 {
		let handle = tokio::spawn(handle_client());
		handles.push(handle);
	}
	for handle in handles {
		handle.await.unwrap();
	}
}

async fn handle_client() {
	// simulate waiting on I/O, like a network call
	tokio::time::sleep(Duration::from_secs(1)).await;
}
```
- benchmarked with `/usr/bin/time -v ./target/release/example`
- took 1.5 seconds
- used 400 MB of memory: just 400 bytes per task!
- CPU utilization: 192% (ran on multiple worker cores)
- compare with OS threads: 10,000 threads failed

## Choose the right tool for the job
| Use case | Spawning an OS thread per job | Threadpool | User space concurrency like async Rust |
|---|---|---|---|
| Parallel prefix sums | Dividing array into 8 chunks | Similar to spawning 8 threads | No advantage for CPU parallelism |
| A million compute-heavy jobs | Inefficient | Run no more than 8 things in parallel | No advantage for CPU parallelism |
| Server that needs to handle 100 connections at a time | Use semaphore to limit number of spawned threads to 100 | Threadpool with 100 threads | Useful if cancellation is needed |
| Server that needs to handle 1 million connections at a time | Inefficient | Prevents more than 8 client connections at a time | Good for IO-bound work |

![[Choose the Right Tool.png]]

## Related
- [[Concurrency, Parallelism, and Rust/Homework Projects/Threadpool|Threadpool]]
- [[Concurrency, Parallelism, and Rust/Coroutines/Coroutines|Coroutines]]
- [[Concurrency, Parallelism, and Rust/Coroutines/Limits of OS Threads and the Coroutine Abstraction|Limits of OS Threads and the Coroutine Abstraction]]
- [[Concurrency, Parallelism, and Rust/Stack Management and Channels/Stack Management and Channels|Stack Management and Channels]]
- [[Concurrency, Parallelism, and Rust/Correctness and Verification/Deadlocks|Deadlocks]]
- [[Concurrency, Parallelism, and Rust/Scaling and Async/Concurrency Across Machines|Concurrency at scale]]

## Industry Standard Terms
| Course term | Industry equivalent |
|---|---|
| Event loop | Reactor pattern (epoll / kqueue loop) |
| Runtime / executor | Tokio, async executor, scheduler |
| Continuation / callback | Callback, handler, promise `then` |
| Stackless coroutine / Future | Async state machine, promise |
| Goroutine | Green thread / user-space thread |
| `epoll_wait()` | I/O multiplexing (`select`, `poll`, `epoll`, `kqueue`) |
