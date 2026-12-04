# Concurrency, Parallelism, and Rust: Concurrency Across Machines

Main problem: how do we have concurrency on **many machines**? They do not have shared memory, machines can fail, and communication is costly.
- scenario: the data doesn't fit on one machine
- **no shared memory**: every remote input is a network message
- **machines fail**: with thousands of machines, some fail during most long jobs
- **high communication cost**: a network round trip is tens to thousands of times slower than passing data between cores

## Attempts
### Threadpool on each machine
- each machine runs a [[Concurrency, Parallelism, and Rust/Homework Projects/Threadpool|threadpool]]; machines send and receive results to coordinate, but moving data costs time
- works well for embarrassingly parallel work with little communication
- works badly when
	- tasks need each other's results -> intermediate data moves across the network
	- we write every send and recv by hand
	- a machine fails partway through
- we want to describe dependencies, and let a runtime decide where each task runs and what data moves

## Dataflow
- **dataflow engine**: the program declares the whole graph up front; the engine reads the input, places the tasks, moves the data, recovers from failures, and reports progress
- computation is in the graph's nodes
- communication is along its edges, and the engine handles it
- far more tasks than workers: the engine schedules them onto the workers

![[Dataflow.png]]

### Three parts
- **programming model**: a small set of operations that scale well -> the engine can partition, schedule, and recover any program built from those operations
- **coordinator**: splits the job into tasks and places them near their input data, so less of it crosses the network
- **workers**: run the tasks they are given, each with a local thread pool
- engines differ in which graphs they allow, and so in what they make easy to write
- the coordinator can become the bottleneck or a single point of failure

## MapReduce
![[MapReduce.png]]

### Map: N items in, N items out
- the functional idea: apply a function to every item, independently
```rust
fn map<T, U, F: Fn(T) -> U>(f: F, d: Vec<T>) -> Vec<U> {
	let mut r = Vec::new();
	for x in d {
		r.push(f(x));
	}
	r
}
```
- `f` should have no side effects: if a machine fails, the engine reruns its map tasks somewhere else
- `f` may capture values, but on many machines each captured value is copied to every worker

### Reduce: N items in, 1 item out
- the functional idea: combine all the items into one by repeatedly applying a function
```rust
fn reduce<U: Copy, F: Fn(U, U) -> U>(f: F, d: &[U]) -> U {
	let mut acc = d[0];
	for &x in &d[1..] {
		acc = f(acc, x);
	}
	acc
}
```
- this is a chain: each step needs the one before, so it can't run in parallel

![[Reduce as a tree.png]]

![[Reduce by key.png]]

### Shuffle
- moving all values with the same key to the same worker, so each key can be reduced in one place
- this is where the communication happens

![[Shuffle is communication.png]]

### Criticism
MapReduce may be a good idea for writing certain types of general-purpose computations, but to the database community, it is: a giant step backward in the programming paradigm for large-scale data-intensive applications.

### What's limiting about MapReduce
- the graph is always map -> shuffle -> reduce
	- joins of two datasets are awkward to write and slow
	- ignores decades of database research on query plans
- every job writes its whole output to disk
	- an iterative algorithm chains many jobs -> it writes and rereads the full dataset every iteration

## Apache Spark
- a dataflow engine whose graph is any DAG of its operations, not just map -> shuffle -> reduce
- intermediate results can be cached in memory instead of written to disk between jobs
	- if multiple servers have the data in their memory, then it is most likely resilient
- data lives in **resilient distributed datasets (RDDs)**

### Resilient Distributed Dataset
- **resilient**: each RDD records its lineage, the operation that built it -> a lost partition is recomputed from its inputs
- **distributed**: an RDD is split into partitions -> each partition is processed as a task on some worker
- **dataset**: built from a file, or from another RDD
- RDDs are immutable: an operation makes a new RDD, so replaying the lineage rebuilds the same data (if the operations are deterministic)

### RDD operations
- **transformations**: build a new RDD from an old one: `map`, `filter`, `groupByKey`, `sortByKey`
	- lazy: they only add to the graph
- **actions**: return a result to the driver or write output: `count`, `collect`, `take`, `saveAsTextFile`
	- an action runs the graph
- lazy evaluation lets Spark see the whole graph before it runs any of it

### Narrow and wide dependencies
- **narrow**: each output partition reads one input partition (`map`, `filter`) -> runs where the data is, no network
- **wide**: each output partition needs data from many input partitions (`groupByKey`, most joins) -> a shuffle, as in MapReduce
- Spark runs a chain of narrow operations as one task per partition, and splits the job into stages at each shuffle

### Partitions live on workers
![[partitions live on workers.png]]
- every task runs the same operation on its own partition -> easy to parallelize, but limits what you can write
- Spark prefers to run each task where its partition already is, to keep data off the network
- a slow task may get a duplicate elsewhere (**speculative execution**); the first to finish wins

## Two ways to program many machines
- **task model** (dataflow)
	- write tasks and their dependencies
	- the runtime places tasks and moves data
	- MapReduce, Spark, rayon on one machine
- **Actor model**
	- write what each worker does, with explicit messages
	- you place work and move data yourself
	- our first try: a pool on every machine

## Related
- [[Concurrency, Parallelism, and Rust/Homework Projects/Threadpool|Threadpool]]
- [[Concurrency, Parallelism, and Rust/Scaling and Async/Async|Async]]
- [[Concurrency, Parallelism, and Rust/Decomposition/Functional and Hybrid Decomposition|Functional and Hybrid Decomposition]]

## Industry Standard Terms
| Course term | Industry equivalent |
|---|---|
| Coordinator | Master / driver / control plane |
| Worker | Executor / node |
| Shuffle | Repartition / all-to-all exchange |
| Narrow / wide dependency | Narrow / wide transformation |
| Actor model | Message-passing (Erlang, Akka) |
