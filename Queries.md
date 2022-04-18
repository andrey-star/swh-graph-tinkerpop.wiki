This page provides a list of domain-specific queries, which should be supported by swh API.

The queries serve practical use, should be expressed in Gremlin, and assessed in terms of performance.

Gremlin-Java language variant is used in the queries.

The python3k dataset is used to run the queries and assess the performance. The graph contains 46 million vertices, and 1.2 billion edges.

***

The [current API](https://docs.softwareheritage.org/devel/swh-graph/api.html) supports a number of queries, implemented natively.

## Leaves
Performs a graph traversal and returns the leaves of the subgraph rooted at the specified source node.

### Gremlin
```java
g.withSideEffect("visited", new HashSet<>())
 .V().not(__.in())
 .repeat(__.out().dedup().where(P.without("visited")).aggregate("visited"))
 .until(__.not(__.out()))
```

### Performance
| Type        | Time | Notes |
| ----------- | ---- | ----- |
| Native with boolean array | 1m 21s   | -- |
| Native with Set           | 1m 57s   | Needs 4-6gb heap space |
| Gremlin                   | 7m 41s   | Needs >6gb heap space |

***

## Earliest containing commit / origin

1. Given a dir or a file find the oldest commit which contains it.
2. Extension of (1) returning one (random) origin containing the commit returned by (1).

Variants:

3. same as (1) but not considering commits older than a given threshold
4. same as (1) but returning the N oldest commits

### Gremlin

TBD

***

## Transitive closure (vault)

1. Given a commit node, return the entire directory tree rooted at it, in a format isomorphic to `ls -lR` (i.e., list all complete paths together with all known associated properties: file names and permissions)
2. Same as (1), but starting from a snapshot node and stopping listing at commit nodes. Format: `src -> dst`; for `snp -> *` edges also include the branch name. Note: this is the moral equivalent of a `git log`.

***

## Takedown notice support (unique contributions by a given origin)

Given an origin, list all nodes that are not found in any other origin.

***

## git blame

Given an origin and a path like `a/b/c` list all pairs `(commit_id, blob_id)` that existed at that path, sorted by reverse chronological order. (Ignore other object types if they ever incarnated that path.)

***

## git bisect (WIP)

to be specified...

iteratively narrow down the commit where a given property holds

## Find forks of a given repository

Based on "shared-commit" definition of https://dl.acm.org/doi/abs/10.1145/3379597.3387450

1. Get all the "root commits" of a given origin
2. Get all the origins reachable from these root commits in the backward graph

***