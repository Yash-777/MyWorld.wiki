#### [`java.util.stream` API](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)

In Java, streams are a powerful API introduced in Java 8 that enable **functional-style operations** on sequences of elements, such as collections or arrays, **without modifying the original data source**.



 * **Stream** = single processing pipeline, Uses one thread.
 * **Parallel Stream** = multiple pipelines running at the same time using multiple threads (ForkJoinPool). JVM decides the number of threads based on available CPU cores

Stream Pipeline Stages:

<table>
  <tr>
    <th>Streams</th>
    <th>Intermediate Operations</th>
    <th>Terminal operation</th>
  </tr>

  <tr>
    <td>
→ Provides data (collection, array, I/O, etc.) to create a stream.
      <pre lang="java">
myList       // Source
.stream()  // Sequential Stream
      </pre>
→ Execution mode can be modified by the <code>BaseStream.sequential() or BaseStream.parallel()</code> methods
      <pre lang="java">
.stream().parallel()
(or)
.parallelStream().sequential()
      </pre>
    </td>
    <td>
→ Take the stream of data from the pipeline (lazy - not executed immediately)<br/>
→ Perform intermediate processing (e.g., filter, map)<br/>
→ Return a new stream to the pipeline
      <pre lang="java">
 .filter(n -> n > 10)  // Intermediate operation
 .map(n -> n * 2)      // Intermediate operation
      </pre>
→ Predicate<T> - Boolean Values Function → used in filter(...)<br/>
→ Function<T, R> - function on apply transforms T → R → used in map(...)
      <pre lang="java">
Predicate<Integer> greaterThan10 = n -> n > 10;
Function<Integer, Integer> doubleValue = n -> n * 2;
  .filter(greaterThan10)
  .map(doubleValue)
      </pre>
    </td>
    <td>
→ Triggers execution<br/>
→ Produces the final result (print, collect, reduce)
      <pre lang="java">
.forEach(System.out::println);
  (or)
.forEach( (e) -> { System.out.println(e); } );
      </pre>
    </td>
  </tr>
</table>

<ul>Stream pipelines may execute either sequentially(one thread) or in parallel(multiple threads).
<li>→ Streams are created with an initial choice of sequential or parallel execution.
<ul>For example <li><code>Collection.stream()</code> creates a _sequential stream_<li><code>Collection.parallelStream()</code> creates a `parallel one`.</ul>
<li>→ This choice of execution mode may be modified by the <code>BaseStream.sequential() or BaseStream.parallel()</code> methods, and may be queried with the <code>BaseStream.isParallel()</code> method.
</ul>

----


> Given a list of objects, how can you use Java Streams to extract two separate lists of distinct, non-null properties from those objects?

<table>
  <tr>
    <th>Combine inside a single stream (recommended)</th>
    <th>Combine two lists after collecting</th>
  </tr>

  <tr>
    <td>
→ <b>flatMap</b> merges them into a single stream<br/>
→ <b>Stream.of(list1, list2)</b> takes both IDs from each participant
      <pre lang="java">
List<String> combinedIds = participantsList.stream()
            .flatMap(p -> Stream.of(p.getTeamLeaderId(), p.getBranchManagerId()))
            .filter(Objects::nonNull)
            .distinct()
            .collect(Collectors.toList());
      </pre>
    </td>
    <td>
→ <b>Stream.concat(list1, list2)</b>
      <pre lang="java">
List<String> teamLeaderIds = participantsList.stream()
            .map(p -> p.getTeamLeaderId())      // Extract team leader IDs
            .filter(Objects::nonNull)          // Remove nulls
            .distinct()                        // Remove duplicates
            .collect(Collectors.toList());
List<String> branchManagerIds = participantsList.stream()
            .filter(p -> p.getBranchManagerId() != null)  // Keep only non-null
            .map(p -> p.getBranchManagerId())             // Extract branch manager IDs
            .distinct()                                   // Remove duplicates
            .collect(Collectors.toList());		
List<String> combined =
        Stream.concat(teamLeaderIds.stream(), branchManagerIds.stream())
                .distinct()
                .collect(Collectors.toList());
      </pre>
    </td>
  </tr>
</table>

----
