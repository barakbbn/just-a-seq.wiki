# just-a-seq

This is just a **sequence** that wraps an array or other Iterable object, Generator function.  
It provides query functionalities and helpers over the items.
___

### Features

* Typescript type definitions
* Lazy/Deferred functionalities, similar to .NET LINQ.

  The actions are only being recorded, and executed when the sequence is iterated or when performing a consuming action.
* Immutable - actions on the sequence won't change it, but return a new sequence with the changes
* Fluent API - chain functions calls to simplify the code
* API that more resemble to JavaScript Array  
  (Since most existing libraries already mimics .Net IEnumerable).
* Additional useful functionalities that can make you more productive.

#### Examples

```typescript
import {asSeq} from '@barkbbn/just-a-seq/optimized';

const students = loadStudents();
const passingStudents = asSeq(students)
  .groupBy(s => s.firstName + ' ' + s.lastName)
  .map(g => ({name: g.key, average: g.average(s => s.grade)}))
  .filter(s => s.average >= 60); // Average of at least 60

const top3Students = passingStudents
  .sortBy(s => s.average, true)
  .thenSortBy(s => s.name)
  .take(3);

console.log('Top 3 Students:', top3Students.toString());

// Output: Top 3 Students: [
//   {name: "Alan Barry", average: 85},
//   {name: "Elen White", average: 68},
//   {name: "John Doe", average: 68}
// ]
```

<details>
<summary><code>function *loadStudents() {</code></summary>

```
  yield {firstName: 'John', lastName: 'Doe', course: 'English', grade: 70};
  yield {firstName: 'John', lastName: 'Doe', course: 'Computers', grade: 82};
  yield {firstName: 'John', lastName: 'Doe', course: 'Art', grade: 52};
  yield {firstName: 'Alan', lastName: 'Barry', course: 'English', grade: 100};
  yield {firstName: 'Alan', lastName: 'Barry', course: 'Art', grade: 100};
  yield {firstName: 'Alan', lastName: 'Barry', course: 'Science', grade: 55};
  yield {firstName: 'Elen', lastName: 'White', course: 'English', grade: 64};
  yield {firstName: 'Elen', lastName: 'White', course: 'Computers', grade: 100};
  yield {firstName: 'Elen', lastName: 'White', course: 'Science', grade: 40};
  yield {firstName: 'Larry', lastName: 'Fox', course: 'Art', grade: 40}; 130
  yield {firstName: 'Larry', lastName: 'Fox', course: 'English', grade: 55};
  yield {firstName: 'Larry', lastName: 'Fox', course: 'Science', grade: 35};
}
```

</details>    
<br>

<!-- Example 2 -->
<details>
<summary><i>Example 2</i></summary>

```typescript
const files: Iterable<{ name: string; size: number; ext: string; }> = getListOfFiles();

asSeq(files)
  .filter(file => file.ext === '.json')
  .chunkByLimit(64 * 1024 * 1024 /* 64MB */, file => file.size, {maxItemsInChunk: 100})
  .forEach((chunk, i) => {
    saveToZip(`chunk-${i}.zip`, chunk.map(file => file.name));
  });
```

</details>
<br>

<!-- Example 3 -->
<details>
<summary><i>Example 3</i></summary>

```typescript
const extensions = new Set(['.txt', '.docx', '.xlsx', '.csv']);
const countOfEachFileType = asSeq(getListOfFiles())
  .filter(file => extensions.has(file.ext))
  .toMapOfOccurrences(file => file.ext)

console.log('count of each file type:', countOfEachFileType);
// Output:
// count of each file type: Map(3) { '.txt' => 24, '.docx' => 28, '.csv' => 24 }
```

</details>
<br>

<!-- Example 4 -->
<details>
<summary><i>Example 4</i></summary>

```typescript
const users = [
  {user: 'sa', group: 'admins'},
  {user: 'system', group: null},
  {user: 'guest', group: 'guests'},
  {user: 'any', group: 'guests'},
  {user: 'me', group: 'admins'}
];

const permissions = [
  {group: 'admins', perm: 'read'},
  {group: 'admins', perm: 'write'},
  {group: 'services', perm: 'exec'},
  {group: 'guests', perm: 'read'},
  {group: 'admins', perm: 'exec'},
];

const usersPermissions = asSeq(users)
  // Match users with permissions having the same group, return object with username and permission name {user, perm}
  .innerJoin(permissions, user => user.group, perm => perm.group, (outer, inner) => ({
    // PS. results could be also mapped like this: ({user}, {perm}) => ({user, perm})
    user: outer.user,
    perm: inner.perm
  }))
  // -> {user: 'sa', perm: 'read'}},
  //    {user: 'sa', perm: 'write'}},
  //    {user: 'sa', perm: 'exec'}},
  //    {user: 'guest', perm: 'read'}},
  //    {user: 'any', perm: 'read'}},
  //    {user: 'me', perm: 'read'}},
  //    {user: 'me', perm: 'write'}},
  //    {user: 'me', perm: 'exec'}}
  // Group by user and select/map only the permission name
  .groupBy(x => x.user, undefined, x => x.perm)
  // -> {key: 'sa',    __group__: [ 'read', 'write', 'exec' ]},
  //    {key: 'guest', __group__: [ 'read' ]},
  //    {key: 'any',   __group__: [ 'read' ]},
  //    {key: 'me' ,   __group__: [ 'read', 'write', 'exec' ]}
  // Map items into object with username and sorted array of permissions
  .map(group => ({user: group.key, permissions: group.sorted().toArray()}))
  // -> {user: 'sa',    permissions: [ 'exec', 'read', 'write' ]},
  //    {user: 'guest', permissions: [ 'read' ]},
  //    {user: 'any',   permissions: [ 'read' ]},
  //    {user: 'me' ,   permissions: [ 'exec', 'read', 'write' ]}
  // Sort by username
  .sortBy(x => x.user)
  // -> {user: 'any',   permissions: [ 'read' ]},
  //    {user: 'guest', permissions: [ 'read' ]},
  //    {user: 'me' ,   permissions: [ 'exec', 'read', 'write' ]}
  //    {user: 'sa',    permissions: [ 'exec', 'read', 'write' ]}
  .toArray();

console.log('Users Permissions:', usersPermissions);
// Output: 
// Users Permissions: [
//   { user: 'any', permissions: [ 'read' ] },
//   { user: 'guest', permissions: [ 'read' ] },
//   { user: 'me', permissions: [ 'exec', 'read', 'write' ] },
//   { user: 'sa', permissions: [ 'exec', 'read', 'write' ] }
// ]
```

</details>
<br>

<!-- Example 5 -->
<details>
<summary><i>Example 5</i></summary>

```typescript
const layers = [
  {layerId: 1, name: 'L-01', points: [{x: 0, y: 0, tag: 'center'}, {x: 1, y: 1, tag: 'opt'}], type: 'static'},
  {layerId: 2, name: 'L-02', points: [{x: 0, y: 0, tag: 'relative'}, {x: 2, y: 2, tag: 'opt'}], type: 'static'},
  {layerId: 3, name: 'L-0A', points: [{x: 0, y: 0, tag: 'relative'}, {x: 3, y: 3, tag: 'relative'}], type: 'static'},
  {layerId: 4, name: 'L-0B', points: [{x: 0, y: 0, tag: 'offset'}, {x: 1, y: 1, tag: 'center'}], type: 'float'},
  {layerId: 5, name: 'L---', points: [{x: 0, y: 0, tag: '-'}, {x: 1, y: 1, tag: '-'}], type: 'hidden'}
];

console.log(asSeq(layers)
  .filter(l => l.type !== 'hidden') // None hidden layers
  .flatMap(l => l.points) // Flat all layers' points into a sequence
  .distinct(p => p.x + ',' + p.y) // Remove duplicate points
  .sortBy(p => p.x) // Sort by x then by y
  .thenSortBy(p => p.y)
  .prepend([{x: -1, y: -1, tag: '-'}]) // Add special point at the beginning
  .map(p => `{${p.x},${p.y}}`) // Map each point to string representation
  .toString() // Convert the sequence into string wrapped in brackets
);
// Output: [{-1,-1},{0,0},{1,1},{2,2},{3,3}]
```

</details>
<br>

<!-- Example 6 -->
<details>
<summary><i>Example 6</i></summary>

```typescript
const graphA = [
  {x: 0, y: 0}, {x: 1, y: 2}, {x: 2, y: 4}, {x: 3, y: 6}, {x: 4, y: 8}, {x: 5, y: 10}
];
const graphB = [
  {x: 0, y: 0}, {x: 1, y: 1}, {x: 2, y: 4}, {x: 3, y: 7}, {x: 4, y: 6}, {x: 5, y: 8}
];

const averageDiff = asSeq(graphA)
  // Match points with same x value, return object with matching points from graphA and graphB {a,b}
  .innerJoin(graphB, a => a.x, b => b.x, (a, b) => ({a, b}))
  // -> {a: {x: 0, y: 0 }, b: {x: 0, y: 0}},
  //    {a: {x: 1, y: 2 }, b: {x: 1, y: 1}},
  //    {a: {x: 2, y: 4 }, b: {x: 2, y: 4}},
  //    {a: {x: 3, y: 6 }, b: {x: 3, y: 7}},
  //    {a: {x: 4, y: 8 }, b: {x: 4, y: 6}},
  //    {a: {x: 5, y: 10}, b: {x: 5, y: 8}}
  // Map each matching item to the absolute difference between y value of points {a,b}
  .map(({a, b}) => Math.abs(a.y - b.y)) // -> 0, 1, 0, 1, 2, 2
  // Calculate average on all the values
  .average(); // -> 1

console.log('Average difference', averageDiff);
// Output: Average difference 1
```

</details>  
<br>

<!-- Example 7 -->
<details>
<summary><i>Example 7</i></summary>

```typescript
const files: Iterable<{ name: string; size: number; ext: string; }> = getListOfFiles();

const chunksOfFiles = asSeq(files)
  .filter(file => file.ext === '.ndjson')
  .sortBy(file => file.size)
  .chunkByLimit(64 * 1024 * 1024 /* Max 64MB MEM */, file => file.size, {maxItemsInChunk: 100});
const chunksOfRecords = chunksOfFiles.map(chunk => chunk
  .map(file => loadfileContent(file.name))
  .map(json => JSON.parse(json))
  .flatMap(obj => buildDbRecords(obj))
);

chunksOfRecords.forEach(recordsSeq => saveToDatabase(recordsSeq));
```

</details>

### Functionality summary

### `Seq` Interface

<!-- aggregate() -->
<details>
  <summary><samp><b>aggregate()</b></samp> - Aggregate the items in the sequence into a single value, by providing an initial-value and result-selector</summary>

<h3><code>aggregate&lt;U, TRes&gt;(initialValue: U, aggregator: (previousValue: U, currentValue: T, currentIndex: number) =&gt; U, resultSelector: (aggregatedValue: U) =&gt; TRes): TRes</code></h3>
  <dl>
    <dt>- initialValue</dt>
    <dd>Initial value start reducing with</dd>
    <dt>- aggregator</dt>
    <dd>Function that takes an accumulated value and the next value in the sequence and return a reduced/accumulated value</dd>
    <dt>- resultSelector</dt>
    <dd>Function that map the aggregated result into a final value (see example)</dd>
  </dl>
 <details>
   <summary><small>Example</small></summary>

```typescript
const dailyTemperatures = asSeq(loadYearlyTemperaturesDailyAverages(2020));
const yearlyAverage = dailyTemperatures.aggregate(
  {count: 0, sum: 0},
  (prev, curr) => ({count: prev.count + curr.measurementsCount, sum: prev.sum + curr.dailyAvgTemperature * curr.measurementsCount}),
  value => value.count? value.sum/value.count: 0
);
```
  </details>
  <hr>
</details>

<!-- aggregateRight() -->
<details>
<summary><samp><b>aggregateRight()</b></samp> - Aggregate the items in reverse order, into a single value, by providing an initial-value and result-selector</summary>

<h3><code>aggregateRight&lt;U, TRes&gt;(initialValue: U, aggregator: (previousValue: U, currentValue: T, currentIndex: number) =&gt; U, resultSelector: (aggregatedValue: U) =&gt; TRes): TRes</code></h3>
  <dl>
    <dt>- initialValue</dt>
    <dd>Initial value start reducing with</dd>
    <dt>- aggregator</dt>
    <dd>Function that takes an accumulated value and the next value in the sequence and return a reduced/accumulated value</dd>
    <dt>- resultSelector</dt>
    <dd>Function that map the aggregated result into a final value (see example)</dd>
  </dl>
 <details>
   <summary><small>Example</small></summary>

```typescript
const dailyTemperatures = asSeq(loadYearlyTemperatures(2020));
const minMaxDiff = dailyTemperatures.aggregateRight(
  {min: Math.MAX_SAFE_INTEGER, max: Math.MIN_SAFE_INTEGER},
  (prev, curr) => ({min: Math.min(prev.min, curr.temperature), max: Math.max(prev.max, curr.temperature)}),
  value => value.max - value.min
);
```
  </details>
  <hr>
</details>

<!-- all() -->
<details>
  <summary><samp><b>all()</b></samp> - <small><i>(same as <b>every</b>)</i></small> Checks whether all items match a condition</summary>

> Note: Returns <code>true</code> if sequence is empty

<h3><code>all(condition: Condition&lt;T&gt;): boolean</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item and returns a truthy or falsy value</dd>
  </dl><hr>
</details>

<!-- any() -->
<details>
  <summary><samp><b>any()</b></samp> - <small><i>(same as <b>some</b>)</i></small> Checks if any item matches a condition</summary>
  <h3><code>any(condition: Condition&lt;T&gt;): boolean</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item and returns a truthy or falsy value</dd>
  </dl><hr>  
</details>

<!-- append() -->
<details>
  <summary><samp><b>append()</b></samp> - <small><i>(same as <b>push</b>)</i></small> Returns a new sequence, with appended items at the end of the sequence</summary>
  <h3><code>append(...items: T[]): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Zero or more items to append</dd>
  </dl><hr>  
</details>

<!-- as() -->
<details>
  <summary><samp><b>as()</b></samp> - <small><i>(Typescript only)</i></small> Cast the sequence's item type to another</summary>

> The sequence instance remains the same

<h3><code>as&lt;U&gt;(): Seq&lt;U&gt;</code></h3>
  <dl>
    <dt>- U generic type</dt>
    <dd>The type to cast to</dd>
  </dl><hr>  
</details>

<!-- asSeq() -->
<details>
  <summary><samp><b>asSeq()</b></samp> - Wraps the sequence with new basic Seq implementation</summary>

> Used in cases need to avoid passing inherited Seq implementation (i.e. SortedSeq, GroupedSeq, etc...)

<h3><code>asSeq(): Seq&lt;T&gt;</code></h3>
  <hr>  
</details>

<!-- at() -->
<details>
  <summary><samp><b>at()</b></samp> - <small><i>(Like Array.at)</i></small> Returns an item at index</summary>
  <h3><code>at(index: number, fallback?: T): T &#124; undefined</code></h3>
  <dl>
    <dt>- index</dt>
    <dd>Zero-based index of the sequence to return an item at.<br>
    If negative, then it's relative to end of sequence</dd>
    <dt>- fallback?</dt>
    <dd>Value to return if index not in range</dd>
  </dl><hr>  
</details>

<!-- average() -->
<details>
  <summary><samp><b>average()</b></samp> - Return the average value from a sequence of numbers</summary>
  <h3><code>average(): T extends number ? number : never</code></h3>

<h3><code>average(selector: Selector&lt;T, number&gt;): number</code></h3>
  <dl>
    <dt>- selector</dt>
    <dd>
    Function that return numeric value from each item in the sequence<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl><hr>  
</details>

<!-- cache() -->
<details>
  <summary><samp><b>cache()</b></samp> - Returns a sequence that will cache the items once iterated</summary>

Used in cases the sequence need to be iterated more than once, and we want to avoid the default behavior that each
iteration will re-consume the entire sequence chain and might introduce unnecessary overhead or potentially different
results for each iteration

> Cache() is a shorthand for <code>const cachedSeq = asSeq(seq.toArray());</code>   
> But by default won't immediately consume the sequence like toArray does

<h3><code>cache(now?: boolean): Seq&lt;T&gt;</code></h3>
Will return a new sequence instance, unless done on already cached sequence
  <dl>
    <dt>- now? <small>[default false]</small></dt>
    <dd>If true will cache the sequence immediately instead of deferring it to first iteration</dd>
  </dl>

 <details>
   <summary><small>Example</small></summary>

```typescript
const cached = asSeq(allStudentsGrades)
  .filter(x => x.grade > 50)
  .sortBy(x => x.course)
  .thensortBy(x => x.grade, true)
  .map(x => ({name: x.firstName + ' ' + x.lastName, course: x.course, grade: x.grade}))
  .cache();

console.log('Top 5 Students', cached
  .filter(x => x.grade > 95)
  .groupBy(x => x.name)
  .map(group => ({name: group.key, grade: group.average(x => x.grade)}))
  .sortBy(x => x.grade, true)
  .take(5)
  .map(x => x.name + ': ' + x.grade)
  .toString()
);

console.log('Top 3 Courses', cached
  .groupBy(x => x.course)
  .map(group => ({course: group.key, grade: group.average(x => x.grade)}))
  .sortBy(x => x.grade, true)
  .take(3)
  .map(x => x.course + ': ' + x.grade)
  .toString()
)
```

  </details>
  <hr>  
</details>

<!-- cartesian() -->
<details>
  <summary><samp><b>cartesian()</b></samp> Produces permutations of items among all provided sequences</summary>

<h3><code>cartesian&lt;Ts extends any[]&gt;(...sources: Iterables&lt;Ts&gt;): Seq&lt;[T, ...Ts]&gt;</code></h3>
> Useful for avoiding nesting for-loops. for example

```typescript
for (const alignment of ['left', 'center', 'right']) {
  for (const orientation of ['horizontal', 'vertical']) {
    for (const disabled of [false, true]) {
      for (const visibility of ['hidden', 'visible'])
        console.log({alignment, orientation, disabled, visibility});
    }
  }
}

// with cartesian()

asSeq(['left', 'center', 'right']).cartesian(
  ['horizontal', 'vertical'],
  [false, true],
  ['hidden', 'visible']).forEach(([alignment, orientation, disabled, visibility]) => {
  console.log({alignment, orientation, disabled, visibility});
});
```

  <dl>
    <dt>- sources</dt>
    <dd>other sequences to produce the cartesian product with</dd>
  </dl>
  <hr>
</details>

<!-- chunk() -->
<details>
  <summary><samp><b>chunk()</b></samp> - Split the sequence into fixed sized chunks</summary>
  <h3><code>chunk(size: number, maxChunks?: number): Seq&lt;Seq&lt;T&gt;&gt;</code></h3>
  <dl>
    <dt>- size</dt>
    <dd>Number of items in each chunk</dd>
    <dt>- maxChunks?</dt>
    <dd>Optional number of maximum chunks</dd>
  </dl>

  <details>
   <summary><small>Example</small></summary>

```typescript
const chunkOfFilesToUpoad = asSeq(loadFilenamesRecursively())
  .filter(file => file.extension === '.txt')
  .sortBy(file => file.name)
  .chunk(100);
  ```

  </details>
  <hr>
</details>

<!-- chunkBy() -->
<details>
  <summary><samp><b>chunkBy()</b></samp> - Split the sequence into chunks according to custom logic</summary>
  <h3><code>chunkBy(splitLogic: (itemInfo: { item: T; index: number; itemNumber: number; chunkNumber: number; userData?: U; }) =&gt; {endOfChunk?: boolean; isLastChunk?: boolean; whatAboutTheItem?: 'KeepIt' | 'SkipIt' | 'MoveToNextChunk'; userData?: U;}, shouldStartNewChunk?: (info: { chunkNumber: number; processedItemsCount: number; userData?: U; }) =&gt; boolean): Seq&lt;Seq&lt;T&gt;&gt;</code></h3>
  <dl>
    <dt>- splitLogic</dt>
    <dd>
    Function that being called for each item and decides how and when to split into chunks<br>
    It's possible that the function will be called for the same item twice, in case the implementation decided to move an item to the next chunk
      <dl>
        <dt>- info</dt>
        <dd>
        Information on the item being processed
          <dl>
            <dt>- item</dt>
            <dd>The next item from the source sequence</dd>
            <dt>- index</dt>
            <dd>The next item's index in the source sequence</dd>
            <dt>- itemNumber</dt>
            <dd>
            The item's number in current chunk (1 based).<br>
            Assist in counting how many items the chunk will have and if it's a new chunk (itemNumber is 1).<br>
            PS. The first item in a chunk will always be included in the chunk to avoid empty chunks
            </dd>
            <dt>- chunkNumber</dt>
            <dd>The number of the current chunk (1 based)</dd>
            <dt>- userData</dt>
            <dd>Optional contextual data carried from last call to the splitLogic function</dd>
            <dt>RETURN</dt>
            <dd>
            Object with info on how to handle the current item and current chunk. 
              <dl>
                <dt>- endOfChunk (Optional, default to false)</dt>
                <dd>Should end/complete/split current chunk or not</dd>
                <dt>- isLastChunk (Optional, default to false)</dt>
                <dd>Determines if this is the last chunk and no more chunking will be done (only effective if also endOfChunk is true)</dd> 
                <dt>whatAboutTheItem (Optional, default to 'KeepIt')</dt>
                <dd>
                How to treat the current item. either keep-it in current chunk, skip-it (not included at all) or move it to the next chunk (only effective if endOfChunk is true).
                </dd>
                <dt>- userData</dt>
                <dd>Optional contextual data to pass to next call the splitLogic function for next item or shouldStartNewChunk() function</dd>
              </dl>
            </dd>
          </dl>
        </dd>
      </dl>
    </dd>
    <dt>- shouldStartNewChunk</dt>
    <dd>
    Optional. Function that being called before starting a new chunk.<br>
    (can be used for not creating chunks at all. i.e. maxChunks=0)
      <dl>
        <dt>- info</dt>
        <dd>
        Information on the to assist in determining if to start a new chunk or not.
          <dl>
            <dt>- chunkNumber</dt>
            <dd>The number of the current chunk to be created (1 based)</dd>
            <dt>- processedItemsCount</dt>
            <dd>The number of items processed so far in the source sequence</dd>
            <dt>- userData</dt>
            <dd>Optional contextual data carried from last call to the processor function</dd>
          </dl>
        </dd>
        <dt>RETURN</dt>
        <dd>
        true - create/start new chunk<br>
        false - no more chunks (stops the chunking process)
        </dd>
      </dl>
    </dd>
  </dl>
  <details>
   <summary><small>Example</small></summary>

```typescript
const LOWER_MEM_LIMIT = 64 * 1024 * 1024; // 64MB
const UPPER_MEM_LIMIT = LOWER_MEM_LIMIT + 4 * 1024 // 4KB additional memory is allowed
const MAX_FILE_IN_CHUNK = 100;

const chunksOfFilesToCopy = asSeq(loadFilenamesRecursively())
  .chunkBy(info => {
    const totalSize = (info.userDate ?? 0) + info.item.sizeInBytes;
    const reachedMaxFilesPerChunk = info.itemNumber === MAX_FILE_IN_CHUNK;
    const endOfChunk = reachedMaxFilesPerChunk || totalSize >= LOWER_MEM_LIMIT;
    const includeCurrentItemInChunk = reachedMaxFilesPerChunk || totalSize <= UPPER_MEM_LIMIT;
    return {
      endOfChunk,
      whatAboutTheItem: includeCurrentItemInChunk? 'KeetIt': 'MoveToNextChunk',
      userDate: endOfChunk? 0: totalSize
    };
  });
  ```

  </details>
  <hr>
</details>

<!-- chunkByLimit() -->
<details>
  <summary><samp><b>chunkByLimit()</b></samp> - Split the sequence into chunks, each with items of sum upto a limit</summary>
  <h3><code>chunkByLimit(limit: number, opts?: { maxItemsInChunk: number; maxChunks?: number; }): T extends number? Seq&lt;Seq&lt;T&gt;&gt;: never</code></h3>
  <dl>
    <dt>- count</dt>
    <dd>Number of items in each chunk</dd>
    <dt>- opts</dt>
    <dd>options for limiting maximum number of items per chunk and maximum number of chunks</dd>
  </dl>
  <h3><code>chunkByLimit(limit: number, selector: (item: T, index: number, itemNumber: number) =&gt; number, opts?: { maxItemsInChunk: number }): Seq&lt;Seq&lt;T&gt;&gt;</code></h3>
  <dl>
    <dt>- selector</dt>
    <dd>Function that returns a number to sum by, preferably on the items' property</dd>
  </dl>
  <details>
   <summary><small>Example</small></summary>

```typescript
const MAX_MEMORY = 64 * 1024 * 1024; // 64MB
const chunkOfFilesToCopy = asSeq(loadFilenamesRecursively())
  .chunkByLimit(MAX_MEMORY, file => file.sizeInBytes, {maxItemsInChunk: 100});
```

  </details>
  <hr>
</details>

<!-- concat() -->
<details>
  <summary><samp><b>concat()</b></samp> - <small><i>(Like Array.concat)</i></small> Combine two or more sequences</summary>
  <h3><code>concat(...items: Iterable&lt;T&gt;[]): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Additional sequences to concatenate to the end of the sequence</dd>
  </dl>
  <h3><code>concat$(...items: (T | Iterable&lt;T&gt;)[]): Seq&lt;T&gt;</code></h3>
  Behaves like Array.concat
  <dl>
    <dt>- items</dt>
    <dd>Additional discrete items or sequences to concatenate to the end of the sequence</dd>
  </dl>
  <hr>
</details>

<!-- consume() -->
<details>
  <summary><samp><b>consume()</b></samp> - Iterates over the items without performing any action</summary>
  <h3><code>consume(): void</code></h3><hr>  
</details>

<!-- count() -->
<details>
  <summary><samp><b>count()</b></samp> - Count number of items in the sequence either all or those that match a condition</summary>
  <h3><code>count(condition?: Condition&lt;T&gt;): number</code></h3>
  <dl>
    <dt>- condition?</dt>
    <dd>
      Function to perform on each item, and returns a truthy or falsy value to determine if to count it.<br>
      If no condition provided, will count how many items in the sequence
    </dd>
  </dl><hr>  
</details>

<!-- diff() -->
<details>
  <summary><samp><b>diff()</b></samp> - Performs a diff with another iterable</summary>

Returns items that only exists in one of the sequences, but not on both

<h3><code>diff(items: Iterable&lt;T&gt;, keySelector?: (item: T) =&gt; unknown): Seq&lt;T&gt;</code></h3>
<h3><code>diff&lt;U&gt;(items: Iterable&lt;U&gt;, keySelector?: (item: T | U) =&gt; unknown): Seq&lt;T | U&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Items to perform a diff with</dd>
    <dt>- keySelector?</dt>
    <dd>Function that returns a comparable value from each item, to match by it.<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl>

<h3><code>diff&lt;U, K&gt;(items: Iterable&lt;U&gt;, firstKeySelector: (item: T) =&gt; K, secondKeySelector: (item: U) =&gt; K): Seq&lt;T | U&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Items to perform a diff with</dd>
    <dt>- firstKeySelector</dt>
    <dd>
    Function that returns a comparable value from each item on the source/main sequence, to match by it.<br>
    Commonly used to select by which property to match the items 
    </dd>
    <dt>- secondKeySelector</dt>
    <dd>
    Function that returns a comparable value from each item on the second sequence (items parameter), to match by it.<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl>

  <details>
    <summary>Illustration</summary>

![diff() animation](images/diff-small.gif) <a href="images/diff-large.gif"><samp>[+]</samp></a>
  </details>
<hr>  
</details>

<!-- diffDistinct() -->
<details>
  <summary><samp><b>diffDistinct()</b></samp> - Perform diff with another sequence and keep only distinct items</summary>

Like diff() but also perform distinct() to remove duplicated items

<h3><code>diffDistinct(items: Iterable&lt;T&gt;, keySelector?: (item: T) =&gt; unknown): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Items to perform a diff with</dd>
    <dt>- keySelector?</dt>
    <dd>Function that returns a comparable value from each item, to match by it<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl>
  <details>
    <summary>Illustration</summary>

![diff() animation](images/diff-distinct-small.gif) <a href="images/diff-distinct-large.gif"><samp>[+]</samp></a>
  </details>
<hr>  
</details>

<!-- diffMatch() -->
<details>
  <summary><samp><b>diffMatch()</b></samp> - Returns matching and different items compared to another iterable</summary>

<h3><code>diffMatch(second: Iterable&lt;T&gt;): { firstMatched: CachedSeq&lt;T&gt;; firstDiff: CachedSeq&lt;T&gt;; secondMatched: CachedSeq&lt;T&gt;; secondDiff: CachedSeq&lt;T&gt;; }</code></h3>
  <dl>
    <dt>- second</dt>
    <dd>The second iterable with items to separate into matching and different items</dd>
    <dt>RETURNS</dt>
    <dd>
    An object with the resulting matches and differences
      <dl>
        <dt>- firstMatched</dt>
        <dd>The items from the first/source sequence that have matching items in the second Iterable</dd>
        <dt>- firstDiff</dt>
        <dd>The items from the first/source sequence that do not exist in the second Iterable</dd>
        <dt>- secondMatched</dt>
        <dd>The items from the second Iterable that have matching items in the first/source sequence</dd>
        <dt>- secondDiff</dt>
        <dd>The items from the second Iterable that do not exist in the first/source sequence</dd>
      </dl>
    </dd>
  </dl>

<h3><code>diffMatch(second: Iterable&lt;T&gt;, keySelector: (item: T) =&gt; unknown): { firstMatched: CachedSeq&lt;T&gt;; firstDiff: CachedSeq&lt;T&gt;; secondMatched: CachedSeq&lt;T&gt;; secondDiff: CachedSeq&lt;T&gt;; }</code></h3>
<h3><code>diffMatch&lt;U = T&gt;(second: Iterable&lt;U&gt;, keySelector: (item: T | U) =&gt; unknown): { firstMatched: CachedSeq&lt;T&gt;; firstDiff: CachedSeq&lt;T&gt;; secondMatched: CachedSeq&lt;U&gt;; secondDiff: CachedSeq&lt;U&gt;; }</code></h3>
  <dl>
    <dt>- keySelector</dt>
    <dd>Function that returns a comparable value from each item, to match by it.<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl>
<h3><code>diffMatch&lt;R, U = T&gt;(second: Iterable&lt;U&gt;, keySelector: (item: T | U) =&gt; unknown, resultSelector: (firstMatched: CachedSeq&lt;T&gt;, firstDiff: CachedSeq&lt;T&gt;, secondMatched: CachedSeq&lt;U&gt;, secondDiff: CachedSeq&lt;U&gt;) =&gt; R): R</code></h3>
  <dl>
    <dt>- resultSelector</dt>
    <dd>
    Function that map the matched and unmatched sequences into custom result
      <dl>
        <dt>- firstMatched</dt>
        <dd>The items from the first/source sequence that have matching items in the second Iterable</dd>
        <dt>- firstDiff</dt>
        <dd>The items from the first/source sequence that do not exist in the second Iterable</dd>
        <dt>- secondMatched</dt>
        <dd>The items from the second Iterable that have matching items in the first/source sequence</dd>
        <dt>- secondDiff</dt>
        <dd>The items from the second Iterable that do not exist in the first/source sequence</dd>
      </dl>
    </dd>
    <dt>RETURNS</dt>
    <dd>The return value of the resultSelector function</dd>
  </dl>
<hr>  
</details>

<!-- distinct() -->
<details>
  <summary><samp><b>distinct()</b></samp> - Return distinct items, by removing duplicated items</summary>

<h3><code>distinct&lt;K&gt;(keySelector?: Selector&lt;T, K&gt;): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- keySelector?</dt>
    <dd>
    Function that returns a comparable value from each item, to match by it for finding duplicates<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl><hr>  
</details>

<!-- distinctUntilChanged() -->
<details>
  <summary><samp><b>distinctUntilChanged()</b></samp> - Remove consecutive duplicates</summary>

<h3><code>distinctUntilChanged(keySelector?: Selector&lt;T, unknown&gt;): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- keySelector?</dt>
    <dd>
    Function that returns a comparable value from each item, to match by it for finding duplicates<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl>

<h3><code>distinctUntilChanged({equals}: { equals(prev: T, next: T): unknown; }): Seq&lt;T&gt;</code></h3>
<dl>
  <dt>- {equals}</dt>
  <dd>
  A Function (specified as the objects' equals property) that checks if two items from the sequence equals or not, for
  finding duplicates
  </dd>
</dl>
  <hr>  
</details>

<!-- endsWith() -->
<details>
  <summary><samp><b>endsWith()</b></samp> - Determines if the sequence includes another sequence at its end</summary>

<h3><code>endsWith(items: Iterable&lt;T&gt;, keySelector?: (item: T) =&gt; unknown): boolean</code></h3>

<h3><code>endsWith&lt;U&gt;(items: Iterable&lt;U&gt;, keySelector: (item: T | U) =&gt; unknown): boolean</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Items to check if exists at the end of the source sequence</dd>
    <dt>- keySelector?</dt>
    <dd>
    Function that returns a comparable value from each item, to match by it.<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl>

<h3><code>endsWith&lt;U, K&gt;(items: Iterable&lt;U&gt;, firstKeySelector: (item: T) =&gt; K, secondKeySelector: (item: U) =&gt; K): boolean</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Items to check if exists at the end of the source sequence by matching by a key</dd>
    <dt>- firstKeySelector</dt>
    <dd>
    Function that returns a comparable value from each item on the source/main sequence, to match by it.<br>
    Commonly used to select by which property to match the items 
    </dd>
    <dt>- secondKeySelector</dt>
    <dd>
    Function that returns a comparable value from each item on the second sequence (items parameter), to match by it.<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl>

<h3><code>endsWith&lt;U = T&gt;(items: Iterable&lt;U&gt;, {equals}: { equals: (t: T, u: U): unknown; }): boolean</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Items to check if exists at the end of the source sequence</dd>
    <dt>- equals</dt>
    <dd>
    Function that checks for equality and returns whether the item from source sequence equals to the item from the second sequence (items parameter)
    </dd>
  </dl>

<hr>  
</details>

<!-- entries() -->
<details>
  <summary><samp><b>entries()</b></samp> - <small><i>(Like Array.entries)</i></small> Returns a sequence of each item paired with its index as tuple [index, item]</summary>

<h3><code>entries(): Seq&lt;[number, T]&gt;</code></h3>
  <hr>  
</details>

<!-- every() -->
<details>
  <summary><samp><b>every()</b></samp> - <small><i>(Like Array.every)</i></small> Checks whether all items match a condition</summary>

> Alias to `all()`

> Always returns true if sequence is empty

<h3><code>every(condition: Condition&lt;T&gt;): boolean</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item and returns a truthy or falsy value</dd>
  </dl><hr>
</details>

<!-- filter() -->
<details>
  <summary><samp><b>filter()</b></samp> - <small><i>(Like Array.filter)</i></small> Keeps only items that match a condition</summary>

<h3><code>filter(condition: Condition&lt;T&gt;): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item and returns a truthy value if it should keep the item or falsy value if it should remove it</dd>
  </dl>
  <h3><code>  filter&lt;S extends T&gt;(typeGuard: (item: T, index: number) =&gt; item is S, thisArg?: any): Seq&lt;S&gt;</code></h3>
  Filter and coerce to Typescript type using type-guard function
    <dl>
    <dt>- typeGuard</dt>
    <dd>Typescript type-guard function to check the item is of desired type and cast the returned sequence to that type</dd>
  </dl>
  <details>
    <summary>Example</summary>

```typescript
import {asSeq, Seq} from '@barakbbn/just-a-seq/optimized';

interface Validator<T = unknown> {
  readonly type: string;

  validate(value: T): [boolean, string];
}

interface RangeValidator extends Validator<number> {
  readonly type: 'Range';
  range: { from: number; to: number; };
}

interface ValidatorContainer<T> extends Validator<T> {
  readonly type: 'Container';
  validators: Validator<T>[];
}

const validators: Validator[] = loadValidators();

const ranges = asSeq(validators)
  .filter((validator): validator is RangeValidator => validator.type === 'Range')
  .map(validator => validator.range);
```

  </details>
  <hr>
</details>

<!-- find() -->
<details>
  <summary><samp><b>find()</b></samp> - <small><i>(Like Array.find)</i></small> Find the first item that matches a condition</summary>

<h3><code>find(condition: Condition&lt;T&gt;, fallback?: T | undefined): T | undefined</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item if it's the one to find</dd>
    <dt>- fallback?</dt>
    <dd>Value to return if not found. default is <code>undefined</code></dd>
  </dl>

<h3><code>find(fromIndex: number, condition: Condition&lt;T&gt;, fallback?: T | undefined): T | undefined</code></h3>
  <dl>
    <dt>- fromIndex</dt>
    <dd>An index to start searching from</dd>
  </dl>
  <hr>
</details>

<!-- findIndex() -->
<details>
  <summary><samp><b>findIndex()</b></samp> - <small><i>(Like Array.find)</i></small> Find the index of the first item that matches a condition</summary>

> Returns <b>-1</b> if not found

<h3><code>findIndex(condition: Condition&lt;T&gt;): number</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item if it's the one to find</dd>
  </dl>

<h3><code>find(fromIndex: number, condition: Condition&lt;T&gt;): number</code></h3>
  <dl>
    <dt>- fromIndex</dt>
    <dd>An index to start searching from</dd>
  </dl>
  <hr>
</details>

<!-- findLast() -->
<details>
  <summary><samp><b>findLast()</b></samp> - Find the last item that matches a condition</summary>

<h3><code>find(condition: Condition&lt;T&gt;, fallback?: T | undefined): T | undefined</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item if it's the one to find</dd>
    <dt>- fallback?</dt>
    <dd>Value to return if not found. default is <code>undefined</code></dd>
  </dl>

<h3><code>find(tillIndex: number, condition: Condition&lt;T&gt;, fallback?: T | undefined): T | undefined</code></h3>
  <dl>
    <dt>- tillIndex</dt>
    <dd>Last index to search till (including)</dd>
  </dl>
  <hr>
</details>

<!-- findLastIndex() -->
<details>
  <summary><samp><b>findLastIndex()</b></samp> - Returns the index of last item that matches a condition</summary>

Returns <b>-1</b> if not found
<h3><code>findLastIndex(condition: Condition&lt;T&gt;): number</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item if it's the one to find</dd>
  </dl>

<h3><code>findLastIndex(fromIndex: number, condition: Condition&lt;T&gt;): number</code></h3>
  <dl>
    <dt>- tillIndex</dt>
    <dd>Last index to search till (including)</dd>  </dl>
  <hr>
</details>

<!-- first() -->
<details>
  <summary><samp><b>first()</b></samp> - Get first item in the sequence (at index 0)</summary>

<h3><code>first(defaultIfEmpty?: T): T | undefined</code></h3>
  <dl>
    <dt>- defaultIfEmpty?</dt>
    <dd>Value to return if sequence is empty. default is <code>undefined</code></dd>
  </dl>
  <hr>
</details>

<!-- firstAndRest() -->
<details>
  <summary><samp><b>firstAndRest()</b></samp> - Splits the sequence into a paired tuple with the first item and a sequence with the rest of the items</summary>

> Similar to spreading `const [first, ...rest] = sequence`   
> But with the **rest** being a lazy sequence (Seq interface)

<h3><code>firstAndRest(defaultIfEmpty?: T): [first:T, rest:Seq&lt;T&gt;] &amp; {first: T; rest:
Seq&lt;T&gt;;}</code></h3>
  <dl>
    <dt>- defaultIfEmpty?</dt>
    <dd>Value to return as <b>first</b> if sequence if empty. default is <code>undefined</code></dd>
    <dt>RETURNS</dt>
    <dd>An object that is both a tuple and with properties:
      <li><code>[first:T, rest:Seq&lt;T&gt;]</code>  - A Tuple with the <b>first</b> item at index 0 and sequence of rest of items at index 1</li>
      <li><code>{first: T; rest: Seq&lt;T&gt;;}</code>  - An object with properties for  <b>first</b> and <b>rest</b></li>
    </dd>
  </dl>
  <hr>
</details>

<!-- flat() -->
<details>
  <summary><samp><b>flat()</b></samp> - <small><i>(Like Array.flat)</i></small> Flatten sequences of sequences by specified depth</summary>

<h3><code>flat&lt;D extends number&gt;(depth?: D): Seq&lt;FlatSeq&lt;T, D&gt;&gt;</code></h3>
  <dl>
    <dt>- depth?</dt>
    <dd>How deep to flatten. default is <b>1</b></dd>
  </dl>
  <hr>
</details>

<!-- flatMap() -->
<details>
  <summary><samp><b>flatMap()</b></samp> - <small><i>(Like Array.flatMap)</i></small> Map each item into Iterable and flat its items into a new sequence</summary>

> flatMap() is a shorthand for <code>const flatSeq = seq.map(x =&gt; x.items).flat();</code>

<h3><code>flatMap&lt;U&gt;(selector: Selector&lt;T, Iterable&lt;U&gt;&gt;): Seq&lt;U&gt;</code></h3>
  <dl>
    <dt>- selector</dt>
    <dd>Function that returns an iterable from each item, to flat it.</dd>
  </dl>

<h3><code>flatMap&lt;V1, TRes = V1&gt;(selector: Selector&lt;T, Iterable&lt;V1&gt;&gt;, mapResult?: (subItem: V1, parent: T, index: number) =&gt; TRes): Seq&lt;TRes&gt;</code></h3>
  <dl>
    <dt>- mapResult</dt>
    <dd>Function used to further map each sub-item to a different value.<br>
    Commonly used to select by which property to extract from the items.
    </dd>
  </dl>

  <details>
    <summary><small>Example</small></summary>

```typescript
const allFilesPaths = foldersSeq.flatMap(f => f.files, (file, folder) => folder.name + '/' + file.name);
```

  </details>

> there are overloads with up to eight selectors, which provide the ability to flat deep hierarchy of Iterables

```typescript
flatMap<V1, V2, TRes = V2>(selector1: (item: T, relativeIndex: number, absoluteIndex: number) => Iterable<V1>,
                           selector2: (subItem: V1, parent: T, relativeIndex: number, absoluteIndex: number) => Iterable<V2>,
                           mapResult: (lastItem: V2, parent: V1, ancestor0: T, relativeIndex: number, absoluteIndex: number) => TRes): Seq<TRes>
```
<dl>
  <dt>- selector1</dt>
  <dd>Function that returns an iterable to flatten from each item in the <u>source</u> sequence</dd>
  <dt>- selector2</dt>
  <dd>Function that returns a child iterable from the parent <u>selector1</u> returned Iterable, to further flatten it</dd>

  <dt>- mapResult</dt>
  <dd>Function to map the items from all source and flattened child iterables, into desired value.<br>
  The function being called for each permutation for items gathered from all flatten iterables.
  </dd>
</dl>

> Each selector/mapping function's parameters provide the items being iterated over.  
> First parameter is the item from the last/current iterated sequence.  
> The rest of the parameters are the parent item, and other ancestor items.  
> Last two parameters are: 
> - the relative index of the last/current item in its sequence  
> - The absolute index relative all the flattened items (Like counting all items starting from zero)

<u>Overload</u>

```typescript
flatMap<V1, V2, V3, TRes = V3>(selector1: (item: T, relativeIndex: number, absoluteIndex: number) => Iterable<V1>,
                               selector2: (subItem: V1, parent: T, relativeIndex: number, absoluteIndex: number) => Iterable<V2>,
                               selector3: (subItem: V2, parent: V1, ancestor0: T, relativeIndex: number, absoluteIndex: number) => Iterable<V3>,
                               mapResult: (lastItem: V3, parent: V2, ancestor1: V1, ancestor0: T, relativeIndex: number, absoluteIndex: number) => TRes): Seq<TRes>
```

<details>
  <summary><small>Example</small></summary>

```typescript
interface MeetupGroup {
  groupName: string;
  events: {
    title: string;
    time: string;
    address?: string;
    link: string[];
    agenda: {
      title: string;
      startTime: string;
      endTime: string;
      speakers: {
        name: string;
        title: string;
        links: { title: string; url: string; }[];
      }[];
    }[];
    attendees: string[];
  }[];
}

const allArchitectsRepos = asSeq(getMeetupGroups())
  .flatMap(group => group.events,
    event => event.agenda,
    agenda => agenda.speakers,
    speaker => speaker.links,
    (link, speaker) => ({speaker, url: link.url})
  )
  .filter(
    speakerLink => speakerLink.url.includes('github.com') &&
      speakerLink.speaker.title.includes('Architect')
  )
  .distinct(speakerLink => `${speakerLink.speaker.name}|${speakerLink.url}`)
  .map(speakerLink => ({
    speaker: speakerLink.speaker.name,
    title: speakerLink.speaker.title,
    repo: speakerLink.url
  }));
```

</details> 

<hr>  
</details>

<!-- forEach() -->
<details>
  <summary><samp><b>forEach()</b></samp> - <small><i>(Like Array.forEach)</i></small> Iterate the sequence items by calling a callback</summary>

> It's possible to break the loop, by returning the `breakLoop` argument provided to the callback

<h3><code>forEach(callback: (x: T, index: number, breakLoop: object) =&gt; void, thisArg?: any): void</code></h3>
  <dl>
    <dt>- callback</dt>
    <dd>Callback function to call for each item in the sequence</dd>
    <dt>- thisArg?</dt>
    <dd>Object to bind as `this` to the callback
    </dd>
  </dl>

> It's advisable to use `for..of` loop instead of `forEach` when the callback is more than 1 line of code

  <details>
    <summary><small>Example</small></summary>

```typescript
let totalSize = 0;
logFilesSeq.forEach((logfile, index, breakLoop) => {
  uploadFile(logfile.path);
  totalSize += logfile.size;
  // Stop uploading if reached 1 GB of files
  if (totalSize >= /*1 GB*/ 1024 ** 3) return breakLoop;
});
```

  </details>
<hr>  
</details>

<!-- groupBy() -->
<details>
  <summary><samp><b>groupBy()</b></samp> - Groups the items according to a key-selector function and returns a sequence of groups</summary>

<h3><code>groupBy&lt;K&gt;(keySelector: Selector&lt;T, K&gt;, toComparableKey?: ToComparableKey&lt;K&gt;): SeqOfGroups&lt;K, T&gt;</code></h3>
  <dl>
    <dt>- keySelector</dt>
    <dd>
    Function that returns a value served as the group's key.<br>
    Commonly used to select by which property to match the items 
    </dd>
    <dt>- toComparableKey?</dt>
    <dd>
    Returns a primitive value that can be compared for equality for the group's key (string, number, boolean, undefined, null)<br>
    In case the group's key is not a comparable value (i.e. an object or array)
    </dd>
    <dt>RETURNS</dt>
    <dd><code>SeqOfGroups</code>interface which is <code>Seq&lt;GroupedSeq&lt;Key, TValue&gt;&gt;</code>with additional functionalities</dd>
  </dl>

<h3><code>groupBy&lt;K, U = T&gt;(keySelector: Selector&lt;T, K&gt;, toComparableKey:  undefined, valueSelector, valueSelector: (item: T, index: number, key: K) =&gt; U): SeqOfGroups&lt;K, T&gt;</code></h3>
<h3><code>groupBy&lt;K, U = T&gt;(keySelector: Selector&lt;T, K&gt;, toComparableKey: ToComparableKey&lt;K&gt;, valueSelector, valueSelector: (item: T, index: number, key: K) =&gt; U): SeqOfGroups&lt;K, T&gt;</code></h3>
  <dl>
    <dt>- valueSelector</dt>
    <dd>Function to map each item to another form, inside each group</dd>
  </dl>

  <details>
    <summary><small>Example</small></summary>

```typescript
const xyz = asSeq([
  {x: 0, y: 0, z: 0},
  {x: 0, y: 0, z: 1},
  {x: 1, y: 1, z: 0},
  {x: 1, y: 1, z: 1},
  {x: 2, y: 2, z: 0},
  {x: 2, y: 2, z: 1}
]);
const groupByXY = xyz.groupBy(
  xyz => ({x: xyz.x, y: xyz.y}), // key: {x, y}
  ({x, y}) => x + ',' + y // comparable: string from 'x,y'
);

const volumeGroupByX = xyz.groupBy(
  xyz => xyz.x, // key: x
  undefined, // Key is already a comparable value
  xyz => xyz.x ** 2 + xyz.y ** 2 + xyz.z ** 2 // Volume
);
```

  </details>
<hr>  
</details>

<!-- groupBy$() -->
<details>
  <summary><samp><b>groupBy$()</b></samp> - Same as groupBy, but expect key to be an object and makes it comparable using JSON.stringify</summary>

<h3><code>groupBy$&lt;K extends object&gt;(keySelector: Selector&lt;T, K&gt;): SeqOfGroups&lt;K, T&gt;</code></h3>
  <dl>
    <dt>- keySelector</dt>
    <dd>
    Function that returns an object that serves as the group's key.<br>
    i.e. <code>seq.groupBy$(user =&gt; ({name: user.name, group: user,group}))</code> 
    </dd>
    <dt>RETURNS</dt>
    <dd><code>SeqOfGroups</code>interface which is <code>Seq&lt;GroupedSeq&lt;Key, TValue&gt;&gt;</code>with additional functionalities</dd>
  </dl>

  <details>
    <summary><small>Example</small></summary>

```typescript
const xyz = asSeq([
  {x: 0, y: 0, z: 0},
  {x: 0, y: 0, z: 1},
  {x: 1, y: 1, z: 0},
  {x: 1, y: 1, z: 1},
  {x: 2, y: 2, z: 0},
  {x: 2, y: 2, z: 1}
]);
const groupByXY = xyz.groupBy$(({x, y}) => ({x, y}));
```

  </details>
<hr>  
</details>

<!-- groupJoin() -->
<details>
  <summary><samp><b>groupJoin()</b></samp> - Groups items from another sequence under each item in this sequence by matching a key value based on them</summary>

The items from the source/outer sequence becomes the keys in the resulting sequence of groups,  
Items from the inner sequence are grouped together under the matched key item from the outer sequence.  
In case no matching items for one of the source items, it will refer to an empty grouped sequence.
> Functionality is variation of Outer Left Join with groupBy()

<h3><code>groupJoin&lt;I, K&gt;(inner: Iterable&lt;I&gt;, outerKeySelector: Selector&lt;T, K&gt;, innerKeySelector: Selector&lt;I, K&gt;): SeqOfGroups&lt;T, I&gt;</code></h3>
  <dl>
    <dt>- inner</dt>
    <dd>The other items to join with</dd>
    <dt>- outerKeySelector</dt>
    <dd>Returns a value that can be compared for equality for the <b>outer</b> item</dd>
    <dt>- innerKeySelector</dt>
    <dd>Returns a value that can be compared for equality for the <b>inner</b> item</dd>
    <dt>RETURNS</dt>
    <dd><code>SeqOfGroups</code>interface which is <code>Seq&lt;GroupedSeq&lt;KOuter, TInner&gt;&gt;</code>with additional functionalities</dd>
  </dl>

  <details>
    <summary><small>Example</small></summary>

```typescript
const outer = asSeq([
  {x: 0, y: 0, z: 0},
  {x: 1, y: 1, z: 0},
  {x: 2, y: 2, z: 0}
]);
const inner = [
  {col: 0, row: 0, value: 0},
  {col: 0, row: 0, value: 1},
  {col: 1, row: 1, value: 11},
  {col: 1, row: 1, value: 12},
  {col: -1, row: -1, value: -1},
];
const grouped = outer.groupJoin(inner,
  ({x, y}) => x + ',' + y, // outer comparable: 'number, number'
  ({col, row}) => col + ',' + row // inner comparable: 'number, number'
);
// Result:
// [
//   {key: {x: 0, y: 0, z: 0}, items: [{col: 0, row: 0, value: 0}, {col: 0, row: 0, value: 1}]},
//   {key: {x: 1, y: 1, z: 0}, items: [{col: 1, row: 1, value: 11}, {col: 1, row: 1, value: 12}]},
//   {key: {x: 2, y: 2, z: 0}, items: []}
// ]
```

  </details>
<hr>  
</details>

<!-- groupJoinRight() -->
<details>
  <summary><samp><b>groupJoinRight()</b></samp> - Same as groupJoin(), but group current sequence items under the other sequence items</summary>

In opposite to groupJoin(), The items from the inner sequence becomes the keys in the resulting sequence of groups,
Items from the outer sequence are grouped together under the matched key item from the inner sequence.
> Functionality is variation of Outer Right Join with groupBy()

<h3><code>groupJoinRight&lt;I, K&gt;(inner: Iterable&lt;I&gt;, outerKeySelector: Selector&lt;T, K&gt;, innerKeySelector: Selector&lt;I, K&gt;): SeqOfGroups&lt;I, T&gt;</code></h3>
  <dl>
    <dt>- inner</dt>
    <dd>The other items to join with</dd>
    <dt>- outerKeySelector</dt>
    <dd>Returns a primitive value that can be compared for equality for the <b>outer</b> item</dd>
    <dt>- innerKeySelector</dt>
    <dd>Returns a primitive value that can be compared for equality for the <b>inner</b> item</dd>
    <dt>RETURNS</dt>
    <dd><code>SeqOfGroups</code>interface which is <code>Seq&lt;GroupedSeq&lt;KInner, TOuter&gt;&gt;</code>with additional functionalities</dd>
  </dl>

  <details>
    <summary><small>Example</small></summary>

```typescript
const outer = asSeq([
  {x: 0, y: 0, z: 0},
  {x: 1, y: 1, z: 0},
  {x: 2, y: 2, z: 0}
]);
const inner = [
  {col: 0, row: 0, value: 0},
  {col: 0, row: 0, value: 1},
  {col: 1, row: 1, value: 11},
  {col: 1, row: 1, value: 12},
  {col: -1, row: -1, value: -1},
];
const grouped = outer.groupJoinRight(inner,
  ({x, y}) => x + ',' + y, // outer comparable: 'number, number'
  ({col, row}) => col + ',' + row // inner comparable: 'number, number'
);
// Result:
// [
//   {key: {col: 0, row: 0, value: 0}, items: [{x: 0, y: 0, z: 0}]},
//   {key: {col: 0, row: 0, value: 1}, items: [{x: 0, y: 0, z: 0}]},
//   {key: {col: 1, row: 1, value: 11}, items: [{x: 1, y: 1, z: 0}]},
//   {key: {col: 1, row: 1, value: 12}, items: [{x: 1, y: 1, z: 0}]},
//   {key: {col: -1, row: -1, value: -1}, items: []}
// ]
```

  </details>
<hr>  
</details>

<!-- hasAtLeast() -->
<details>
  <summary><samp><b>hasAtLeast()</b></samp> - Checks whether the sequence has at least minimum number of items</summary>
  Since the sequence is not necessarily an array, than it's more optimized to use hasAtLeast() instead count()
  <h3><code>hasAtLeast(count: number): boolean</code></h3>
  <dl>
    <dt>- count</dt>
    <dd>Number of items to check if the sequence contains</dd>
  </dl>
  <details>
    <summary><small>Example</small></summary>

```typescript
const files: Iterable<File> = iterateFiles('/'); // there might be 1 Million files
const shouldCompress = asSeq(files).hasAtLeat(1000);
// It' better than: [...files].length >= 1000;
```

  </details>
<hr>  
</details>

<!-- ifEmpty() -->
<details>
  <summary><samp><b>ifEmpty()</b></samp> - Returns another sequence if this sequence is empty, otherwise return the same sequence</summary>

<h3><code>ifEmpty(value: T): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- value</dt>
    <dd>Return a sequence with this <b>value</b> if this sequence is empty</dd>
  </dl>
  <h3><code>ifEmpty({useSequence}: { useSequence: Iterable&lt;T&gt; }): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- useSequence</dt>
    <dd>A sequence to return if sequence this is empty</dd>
  </dl>
  <h3><code>ifEmpty({useFactory}: { useFactory: () =&gt; T; }): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- useFactory</dt>
    <dd>A Function that returns alternative sequence, if this sequence is empty</dd>
  </dl>
  <details>
    <summary><small>Example</small></summary>

```typescript
const allItems: Iterable<{ id: number; name: string }> = loadLatestItems();

const itemsSeq1 = asSeq(allItems).ifDefault({id: 0, name: 'There are not Items'});
const itemsSeq2 = asSeq(allItems).ifDefault({useSequence: loadHistoryItems()}); // Load in advance history items
const itemsSeq3 = asSeq(allItems).ifDefault({useFactory: () => loadHistoryItems()}); // Load history items only if needed
```

  </details>
  <hr>  
</details>

<!-- includes() -->
<details>
  <summary><samp><b>includes()</b></samp> - <small><i>(Like Array.includes)</i></small> Checks whether an item exists in the sequence</summary>

<h3><code>includes(itemToFind: T, fromIndex?: number): boolean</code></h3>
  <dl>
    <dt>- itemToFind</dt>
    <dd>Item to search for</dd>
    <dt>- fromIndex?</dt>
    <dd>An index to start searching from</dd>
  </dl>
  <hr>
</details>

<!-- includesAll() -->
<details>
  <summary><samp><b>includesAll()</b></samp> - Checks whether the sequence includes all the items of another sequence</summary>

> The check doesn't care about the order of the items to search for

<h3><code>includesAll&lt;U = T&gt;(items: Iterable&lt;U&gt;, keySelector?: (item: T | U) =&gt; unknown): boolean</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Items to check exists in the sequence</dd>
    <dt>- keySelector?</dt>
    <dd>Function that returns a comparable value from each item, to match by it</dd>
  </dl>

<h3><code>includesAll&lt;U, K&gt;(items: Iterable&lt;U&gt;, firstKeySelector: (item: T) =&gt; K, secondKeySelector: (item: U) =&gt; K): boolean</code></h3>
  <dl>
    <dt>- firstKeySelector</dt>
    <dd>Function that returns a comparable value from each item in the <b>first</b> sequence, to match by it from the second sequence</dd>
    <dt>- secondKeySelector</dt>
    <dd>Function that returns a comparable value from each item in the <b>second</b> sequence, to match by it with items from the first sequence</dd>
  </dl>
  <hr>
</details>

<!-- includesAny() -->
<details>
  <summary><samp><b>includesAny()</b></samp> - Checks whether the sequence includes any items from another sequence</summary>

<h3><code>includesAny&lt;U = T&gt;(items: Iterable&lt;U&gt;, keySelector?: (item: T | U) =&gt; unknown): boolean</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Items to check exists in the sequence</dd>
    <dt>- keySelector?</dt>
    <dd>Function that returns a comparable value from each item, to match by it</dd>
  </dl>

<h3><code>includesAny&lt;U, K&gt;(items: Iterable&lt;U&gt;, firstKeySelector: (item: T) =&gt; K, secondKeySelector: (item: U) =&gt; K): boolean</code></h3>
  <dl>
    <dt>- firstKeySelector</dt>
    <dd>Function that returns a comparable value from each item in the <b>first</b> sequence, to match by it from the second sequence</dd>
    <dt>- secondKeySelector</dt>
    <dd>Function that returns a comparable value from each item in the <b>second</b> sequence, to match by it with items from the first sequence</dd>
  </dl>
  <hr>
</details>

<!-- includesSubSequence() -->
<details>
  <summary><samp><b>includesSubSequence()</b></samp> - Checks whether the sequence includes another sequence</summary>

> It differs from includesAll() by checking items also in same order

<h3><code>includesSubSequence&lt;U = T&gt;(subSequence: Iterable&lt;U&gt;, keySelector?: (item: T | U) =&gt; unknown): boolean</code></h3>
  <dl>
    <dt>- subSequence</dt>
    <dd>Items to check all of them exists in the sequence in same order</dd>
    <dt>- keySelector?</dt>
    <dd>Function that returns a comparable value from each item, to match by it</dd>
  </dl>

<h3><code>includesSubSequence&lt;U = T&gt;(subSequence: Iterable&lt;U&gt;, fromIndex: number, keySelector?: (item: T | U) =&gt; unknown): boolean</code></h3>
  <dl>
    <dt>- fromIndex</dt>
    <dd>An index to start searching from</dd>
  </dl>

<h3><code>includesSubSequence&lt;U = T&gt;(subSequence: Iterable&lt;U&gt;, options?: {equals(a: T, b: U): unknown}): boolean</code></h3>
  <dl>
    <dt>- subSequence</dt>
    <dd>Items to check all of them exists in the sequence in same order</dd>
    <dt>- options?</dt>
    <dd>An object with the following options:
    <dl>
      <dt>equals</dt>
      <dd>Function that checks if and item from first sequence equals to an item from the second</dd>
    </dl>
    </dd>
  </dl>

<h3><code>includesSubSequence&lt;U = T&gt;(subSequence: Iterable&lt;U&gt;, fromIndex: number, options?: {equals(a: T, b: U): unknown}): boolean</code></h3>
  <dl>
    <dt>- fromIndex</dt>
    <dd>An index to start searching from</dd>
  </dl>
  <hr>
</details>

<!-- indexOf() -->
<details>
  <summary><samp><b>indexOf()</b></samp> - <small><i>(Like Array.indexOf)</i></small> Returns the index of an item in the sequence</summary>

> Returns <b>-1</b> if not found

<h3><code>indexOf(item: T, fromIndex?: number): number</code></h3>
  <dl>
    <dt>- item</dt>
    <dd>Item to search for</dd>
    <dt>- fromIndex?</dt>
    <dd>An index to start searching from</dd>
  </dl>
  <hr>
</details>

<!-- indexOfSubSequence() -->
<details>
  <summary><samp><b>indexOfSubSequence()</b></samp> - Returns an index of a sub-sequence that's included in the sequence</summary>

> Returns <b>-1</b> if not found

<h3><code>indexOfSubSequence&lt;U = T&gt;(subSequence: Iterable&lt;U&gt;, keySelector?: (item: T | U) =&gt; unknown): boolean</code></h3>
  <dl>
    <dt>- subSequence</dt>
    <dd>Items to check all of them exists in the sequence in same order</dd>
    <dt>- keySelector?</dt>
    <dd>Function that returns a comparable value from each item, to match by it</dd>
  </dl>

<h3><code>indexOfSubSequence&lt;U = T&gt;(subSequence: Iterable&lt;U&gt;, fromIndex: number, keySelector?: (item: T | U) =&gt; unknown): boolean</code></h3>
  <dl>
    <dt>- fromIndex</dt>
    <dd>And index to start searching from</dd>
  </dl>

<h3><code>indexOfSubSequence&lt;U = T&gt;(subSequence: Iterable&lt;U&gt;, options?: {equals(a: T, b: U): unknown}): boolean</code></h3>
  <dl>
    <dt>- subSequence</dt>
    <dd>Items to check all of them exists in the sequence in same order</dd>
    <dt>- options?</dt>
    <dd>An object with the following options:
    <dl>
      <dt>equals</dt>
      <dd>Function that checks if and item from first sequence equals to an item from the second</dd>
    </dl>
    </dd>
  </dl>

<h3><code>indexOfSubSequence&lt;U = T&gt;(subSequence: Iterable&lt;U&gt;, fromIndex: number, options?: {equals(a: T, b: U): unknown}): boolean</code></h3>
  <dl>
    <dt>- fromIndex</dt>
    <dd>An index to start searching from</dd>
  </dl>
  <hr>
</details>

<!-- innerJoin() -->
<details>
  <summary><samp><b>innerJoin()</b></samp> - Returns a sequence with only matching pairs of items from both sequences</summary>

<h3><code>innerJoin<I, R = { outer: T; inner: I }>(inner: Iterable&lt;I&gt;, outerKeySelector: Selector&lt;T, K&gt;, innerKeySelector: Selector&lt;I, K&gt;, resultSelector?: (outer: T, inner: I) =&gt; R): Seq&lt;R&gt;</code></h3>
  <dl>
    <dt>- inner</dt>
    <dd>The other items to join with</dd>
    <dt>- outerKeySelector</dt>
    <dd>Returns a value that can be compared for equality from the <b>outer</b> item</dd>
    <dt>- innerKeySelector</dt>
    <dd>Returns a value that can be compared for equality from the <b>inner</b> item</dd>
    <dt>- resultSelector?</dt>
    <dd>
    Function that map the pair of items from outer and inner sequences into a different value.<br>
    By default the resulting values is <code>{ outer: T; inner: I }</code>
    </dd>
  </dl>
  <details>
    <summary>Illustration</summary>

![diff() animation](images/inner-join-small.gif) <a href="images/inner-join-large.gif"><samp>[+]</samp></a>
  </details>
  <hr>
</details>

<!-- insert() -->
<details>
  <summary><samp><b>insert()</b></samp> - Insert one or more sequences at specified index</summary>

<h3><code>insert(atIndex: number, ...items: Iterable&lt;T&gt;[]): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- atIndex</dt>
    <dd>Index in sequence to insert the other sequences at</dd>
    <dt>- items</dt>
    <dd>One or more sequences to insert at the specified index</dd>
  </dl>
  <hr>
</details>

<!-- insertAfter() -->
<details>
  <summary><samp><b>insertAfter()</b></samp> - Search first item that matches a condition and insert new items immediately after it</summary>

<h3><code>insertAfter(condition: Condition&lt;T&gt;, ...items: Iterable&lt;T&gt;[]): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item if it's the one to find</dd>
    <dt>- items</dt>
    <dd>One or more sequences to insert</dd>
  </dl>
  <hr>
</details>

<!-- insertBefore() -->
<details>
  <summary><samp><b>insertBefore()</b></samp> - Search first item that matches a condition and insert new items just before it</summary>

<h3><code>insertBefore(condition: Condition&lt;T&gt;, ...items: Iterable&lt;T&gt;[]): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item if it's the one to find</dd>
    <dt>- items</dt>
    <dd>One or more sequences to insert</dd>
  </dl>
  <hr>
</details>

<!-- interleave() -->
<details>
  <summary><samp><b>interleave()</b></samp> - Interleave items from several sequences together into a single sequence</summary>

<h3><code>interleave(...others: Iterable<T>[]): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- others</dt>
    <dd>The other sequences to interleave items from</dd>
  </dl>
  <hr>
</details>

<!-- intersect() -->
<details>
  <summary><samp><b>intersect()</b></samp> - Return <b>distinct</b> items that only exists in both sequences</summary>

<h3><code>intersect(items: Iterable&lt;T&gt;, keySelector?: (item: T) =&gt; unknown): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>The other items to intersect with</dd>
    <dt>- keySelector</dt>
    <dd>Returns a value that can be compared for equality from the source items and the <i>items</i> parameter.<br>
    <i>If not specified, items will be compared to one another</i>
    </dd>
  </dl>
  <details>
    <summary>Illustration</summary>

![intersect() animation](images/intersect-small.gif) <a href="images/intersect-large.gif"><samp>[+]</samp></a>
  </details>
  <hr>
</details>

<!-- intersectBy() -->
<details>
  <summary><samp><b>intersectBy()</b></samp> - Return <b>distinct</b> items from the source sequence that only have their key exists in collection of provided keys</summary>

<h3><code>intersectBy&lt;K&gt;(keys: Iterable&lt;K&gt;, keySelector: Selector&lt;T, K&gt;): Seq&lt;T&gt;</code></h3>
<h3><code>intersectBy&lt;K&gt;(keys: ReadonlySet&lt;K&gt;, keySelector: Selector&lt;T, K&gt;): Seq&lt;T&gt;</code></h3>
<h3><code>intersectBy&lt;K&gt;(keys: ReadonlyMap&lt;K, unknown&gt;, keySelector: Selector&lt;T, K&gt;): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- keys</dt>
    <dd>The keys to intersect with</dd>
    <dt>- keySelector</dt>
    <dd>Returns a key value from the source items that can be checked if exists in the <i>keys</i> parameter.<br>
    </dd>
  </dl>

  <hr>
</details>

<!-- intersperse() -->
<details>
  <summary><samp><b>intersperse()</b></samp> - Insert a value between every item</summary>

<h3><code>intersperse(separator: T, insideOut?: boolean): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- separator</dt>
    <dd>A value to insert after each item</dd>
    <dt>- insideOut? [default false]</dt>
    <dd>If true, separator value will be inserted as the first and last item<b>outer</b> item</dd>
  </dl>
  <h3><code>intersperse&lt;U = T, TPrefix = T, TSuffix = T&gt;(separator: U, opts?: { prefix?: TPrefix; suffix?: TSuffix }): Seq&lt;TPrefix | T | U | TSuffix&gt</code></h3>
  Optionally add a prefix and/or suffix to the sequence 
  <dl>
    <dt>- opts?</dt>
    <dd>
    Options to affect how to intersperse the sequence<br>
    - prefix?<br>
      Prefix value to insert as the first item in the sequence<br>
    - suffix?<br>
      Prefix value to insert as the last item in the sequence
    </dd>
  </dl>
  <hr>
</details>

<!-- intersperseBy() -->
<details>
  <summary><samp><b>intersperseBy()</b></samp> - Insert a value between every item using a factory function</summary>

  <h3><code>intersperseBy&lt;U&gt;(separatorFactory: (info: { prevItem: T; hasPervItem: boolean; prevItemIndex: number; nextItem: T; hasNextItem: boolean; isPrefixSeparator: boolean; isSuffixSeparator: boolean; }) => U, separatorAlignment?: 'Inner' | 'Outer' | 'Left' | 'Right'): Seq&lt;T | U&gt;</code></h3>
  <dl>
    <dt>- separatorFactory</dt>
    <dd>A function that returns a separator value
      <dl>
        <dt>- info parameter</dt>
        <dd>Contextual information on the source sequence and the items adjacent to the separator
          <dl>
            <dt>- prevItem</dt>
            <dd>
              The item from the source sequence that is to the left of the separator<br>
              value is <code>undefined</code> when separator is inserted at the start of the sequence (separatorAlignment is either 'Outer' or 'Left')
            </dd>
            <dt>- hasPervItem</dt>
            <dd>
            Indicates if prevItem property has a value or not.<br>
            It's only <code>false</code> when a separator is inserted at the start of the sequence (separatorAlignment is either 'Outer' or 'Left').<br>
            otherwise it's <code>true</code>
            </dd>
            <dt>- prevItemIndex</dt>
            <dd>
              The index of the source item that is left to the separator<br>
              value is <code>-1</code> when separator is inserted at the start of the sequence (separatorAlignment is either 'Outer' or 'Left')
            </dd>          
            <dt>- nextItem</dt>
            <dd>
              The item from the source sequence that is to the right of the separator<br>
              value is <code>undefined</code> when separator is inserted at the end of the sequence (separatorAlignment is either 'Outer' or 'Right')
            </dd>
            <dt>- hasNextItem</dt>
            <dd>
            Indicates if nextItem property has a value or not.<br>
            It's only <code>false</code> when a separator is inserted at the end of the sequence (separatorAlignment is either 'Outer' or 'Right').<br>
            otherwise it's <code>true</code>
            </dd>
            <dt>- isPrefixSeparator</dt>
            <dd>Indicates if the separator is that one at the start of the sequence or not</dd>
            <dt>- isSuffixSeparator</dt>
            <dd>Indicates if the separator is that one at the end of the sequence or not</dd>
          </dl>
        </dd>
      </dl>
    </dd>
    <dt>- separatorAlignment? [default 'Inner']</dt>
    <dd>Determined how to intersperse the separator with the source items
      <dl>
        <dt>- 'Inner'  (the default)</dt>
        <dd>A separator value is inserted between the source items</dd>
        <dt>- 'Outer'</dt>
        <dd>A separator value is also inserted as the start of the sequence and at the end of the sequence<br>
        i.e. asSeq([0,1,2]).intersperseBy(info => info.isPrefixSeparator? '<' : info.isSuffixSeparator? '>' : '-', 'Outer').toArray();<br>
        Result sequence: [ '<',0,'-',1,'-',2,'>' ]
        </dd>
        <dt>- 'Left'</dt>
        <dd>A separator value is also inserted as the start of the sequence<br>
        i.e. asSeq([1,2,3]).intersperseBy( () => 0, 'Left').toArray();<br>
        Result sequence: [ 0,1,0,2,0,3 ]
        </dd>
        <dt>- 'Right'</dt>
        <dd>A separator value is also inserted as the end of the sequence<br>
        i.e. asSeq([1,2,3]).intersperseBy( () => 0, 'Left').toArray();<br>
        Result sequence: [ 1,0,2,0,3,0 ]
        </dd>
      </dl>
    </dd>
  </dl>
  <hr>
</details>

<!-- isEmpty() -->
<details>
  <summary><samp><b>isEmpty()</b></samp> - Checks whether the sequence is empty</summary>

<h3><code>isEmpty(): boolean</code></h3>
  <hr>
</details>

<!-- join() -->
<details>
  <summary><samp><b>join()</b></samp> - <small><i>(Like Array.join)</i></small> Joins the items into a string using a separator (plus some more abilities)</summary>

> Same as toString()

<h3><code>join(separator?: string): string</code></h3>
  <dl>
    <dt>- separator? [default: ',' ]</dt>
    <dd>String value to insert between each item when converting to a string</dd>
  </dl>
  <h3><code>join(opts: { start?: string; separator?: string, end?: string; }): string</code></h3>
  <dl>
    <dt>- opts</dt>
    <dd>
    - start?<br>
    Optional string to put as the start of the resulting string.<br>
    - end?<br>
    Optional string to put as the end of the resulting string.<br>
    </dd>
  </dl>
  <hr>
</details>

<!-- last() -->
<details>
  <summary><samp><b>last()</b></samp> - Returns the last item in the sequence</summary>

<h3><code>last(): T | undefined</code></h3>
If sequence is empty, returns undefined
<h3><code>last(fallback: T): T</code></h3>
If sequence is empty, returns a fallback value
  <hr>
</details>

<!-- lastIndexOf() -->
<details>
  <summary><samp><b>lastIndexOf()</b></samp> - <small><i>(Like Array.lastIndexOf)</i></small> Returns the index of an item being searched from the end of the sequence</summary>

> Returns <b>-1</b> if not found

<h3><code>lastIndexOf(item: T, fromIndex?: number): number</code></h3>
  <dl>
    <dt>- item</dt>
    <dd>Item to search for</dd>
    <dt>- fromIndex?</dt>
    <dd>An index to start searching from</dd>
  </dl>
  <hr>
</details>

<!-- length() -->
<details>
  <summary><samp><b>length()</b></samp> - Returns number of items in the sequence</summary>

<h3><code>length(): number</code></h3>
  <hr>
</details>

<!-- map() -->
<details>
  <summary><samp><b>map()</b></samp> - <small><i>(Like Array.map)</i></small> Maps each item in the sequence into a different form</summary>

<h3><code>map&lt;U = T&gt;(mapFn: Selector&lt;T, U&gt;): Seq&lt;U&gt;</code></h3>
  <dl>
    <dt>- mapFn</dt>
    <dd>Mapping function called on each item and returns another desired value</dd>
  </dl>
  <hr>
</details>

<!-- max() -->
<details>
  <summary><samp><b>max()</b></samp> - Return the maximum value from a sequence of numbers</summary>
  <h3><code>max(): T extends number ? number : never</code></h3>

<h3><code>max(selector: Selector&lt;T, number&gt;): number</code></h3>
  <dl>
    <dt>- selector</dt>
    <dd>
    Function that return numeric value from each item in the sequence<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl><hr>  
</details>

<!-- min() -->
<details>
  <summary><samp><b>min()</b></samp> - Return the minimum value from a sequence of numbers</summary>
  <h3><code>min(): T extends number ? number : never</code></h3>

<h3><code>min(selector: Selector&lt;T, number&gt;): number</code></h3>
  <dl>
    <dt>- selector</dt>
    <dd>
    Function that return numeric value from each item in the sequence<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl><hr>  
</details>

<!-- move() -->
<details>
  <summary><samp><b>move()</b></samp> - Moves range of items within the sequence to a new position</summary>

<h3><code>move(from: number, count: number, to: number): Seq&lt;U&gt;</code></h3>
  <dl>
    <dt>- from</dt>
    <dd>Index to start moving items from</dd>
    <dt>- count</dt>
    <dd>Number of items to move</dd>
    <dt>- to</dt>
    <dd>Index to place the moved segment at</dd>
  </dl>
  <hr>
</details>

<!-- ofType() -->
<details>
  <summary><samp><b>ofType()</b></samp> - Keeps only items of specified type</summary>
  <h3><code>ofType(type: 'number'): Seq&lt;number&gt;</code></h3>
  <h3><code>ofType(type: typeof Number): Seq&lt;number&gt;</code></h3>
  Keeps only numeric values
  <h3><code>ofType(type: 'string'): Seq&lt;string&gt;</code></h3>
  <h3><code>ofType(type: typeof String): Seq&lt;string&gt;</code></h3>
  Keeps only string values
  <h3><code>ofType(type: 'boolean'): Seq&lt;boolean&gt;</code></h3>
  <h3><code>ofType(type: typeof Boolean): Seq&lt;boolean&gt;</code></h3>
  Keeps only boolean values
  <h3><code>ofType(type: 'function'): Seq&lt;Function&gt;</code></h3>
  Keeps only values which are functions values
  <h3><code>ofType(type: 'symbol'): Seq&lt;symbol&gt;</code></h3>
  <h3><code>ofType(type: typeof Symbol): Seq&lt;symbol&gt;</code></h3>
  Keeps only values which are symbols
  <h3><code>ofType(type: 'object'): Seq&lt;object&gt;</code></h3>
  <h3><code>ofType(type: typeof Object): Seq&lt;object&gt;</code></h3>
  Keeps only values which are objects
  <h3><code>ofType&lt;V extends Class&gt;(type: V): Seq&lt;InstanceType&lt;V&gt;&gt;</code></h3>
  Keeps only objects of specified class
  <hr>  
</details>

<!-- padEnd() -->
<details>
  <summary><samp><b>padEnd()</b></samp> - Fill the sequence with a given value in case it's shorter than desired length</summary>
  <h3><code>padEnd(length: number, value: T): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- length</dt>
    <dd>The minimum length of the resulting sequence, which will be padded if source sequence is shorter</dd>
    <dt>- value</dt>
    <dd>The value to pad with</dd>
  </dl>
<hr>
</details>

<!-- padStart() -->
<details>
  <summary><samp><b>padStart()</b></samp> - Fill the start of sequence with a given value in case it's shorter than desired length</summary>
  <h3><code>padStart(length: number, value: T): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- length</dt>
    <dd>The minimum length of the resulting sequence, which will be padded if source sequence is shorter</dd>
    <dt>- value</dt>
    <dd>The value to pad with</dd>
  </dl>
<hr>
</details>

<!-- partition() -->
<details>
  <summary><samp><b>partition()</b></samp> - Split items by condition into sequences of matched items and unmatched items</summary>

<h3><code>partition(condition: Condition&lt;T&gt;): [matched: CachedSeq&lt;T&gt;, unmatched: CachedSeq&lt;T&gt;] & {
matched: CachedSeq&lt;T&gt;, unmatched: CachedSeq&lt;T&gt; }</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item and returns a truthy value when item is considered as matched or falsy value when unmatched</dd>
    <dt>RETURNS</dt>
    <dd>An object that is both a tuple and with properties:
      <li><code>[matched:CachedSeq&lt;T&gt;, unmatched:CachedSeq&lt;T&gt;]</code>  - A Tuple with the <b>matched</b> cached-sequence at index 0 and the <b>unmatched</b> cached-sequence at index 1</li>
      <li><code>{matched: CachedSeq&lt;T&gt;; unmatched: CachedSeq&lt;T&gt;;}</code>  - An object with properties for <b>matched</b> and <b>unmatched</b></li>
    </dd>
  </dl>

<h3><code>partition&lt;U&gt;(condition: Condition&lt;T&gt;, resultSelector: (matched: CachedSeq&lt;T&gt;, unmatched: CachedSeq&lt;T&gt;) =&gt; U): U</code></h3>
  <dl>
    <dt>- resultSelector</dt>
    <dd>
    Function that map the matched and unmatched sequences into custom result
    </dd>
    <dt>RETURNS</dt>
    <dd>The return value of the resultSelector function</dd>
  </dl>

<h3><code>partition&lt;S extends T&gt;(typeGuard: (item: T, index: number) =&gt; item is S): [matched: CachedSeq&lt;S&gt;, unmatched: CachedSeq&lt;T&gt;] & { matched: CachedSeq&lt;S&gt;, unmatched: CachedSeq&lt;U&gt; }</code></h3>
Match and coerce to Typescript type using type-guard function
  <dl>
    <dt>- typeGuard</dt>
    <dd>Typescript type-guard function to check the item is of desired type and cast the items in the returned sequence of <b>matched</b> to that type</dd>
    <dt>RETURNS</dt>
    <dd>An object that is both a tuple and with properties:
    <li><code>[matched:CachedSeq&lt;S&gt;, unmatched:CachedSeq&lt;T&gt;]</code>  - A Tuple with the <b>matched</b> cached-sequence at index 0 and the <b>unmatched</b> cached-sequence at index 1</li>
    <li><code>{matched: CachedSeq&lt;S&gt;; unmatched: CachedSeq&lt;T&gt;;}</code>  - An object with properties for <b>matched</b> and <b>unmatched</b></li>
    </dd>
  </dl>

<h3><code>partition&lt;S extends T, U&gt;(typeGuard: (item: T, index: number) =&gt; item is S, resultSelector: (matched: CachedSeq&lt;S&gt;, unmatched: CachedSeq&lt;T&gt;) =&gt; U): U</code></h3>
Match and coerce to Typescript type using type-guard function
<dl>
<dt>- typeGuard</dt>
<dd>Typescript type-guard function to check the item is of desired type and cast the items in the returned sequence of <b>matched</b> to that type</dd>
  <dt>- resultSelector</dt>
  <dd>
  Function that map the matched and unmatched sequences into custom result
  </dd>
  <dt>RETURNS</dt>
  <dd>The return value of the resultSelector function</dd>
  </dl>

  <details>
    <summary>Example</summary>

```typescript
interface Measurement {
  x: number;
  y: number;
  value: number;
  info: string;
};

interface MeasurementEx extends Measurement {
  z: number;
};

const measurements: Measurement[] = [
  {x: 1, y: 1, value: 60},
  {x: 2, y: 2, value: 15, z: 2},
  {x: 3, y: 3, value: 06},
  {x: 4, y: 4, value: 99, z: 4}
];

const [aboveFifty, fiftyAndBelow] = asSeq(measurements).partition(x => x.value > 50);
// -> [
//      [ {x:1, y:1, value: 60}, {x:4, y:4, value: 99, z: 4} ],
//      [ {x:2, y:2, value: 15, z: 2}, {x:3, y:3, value: 06} ]
//    ]

const {matched, unmatched} = asSeq(measurements).partition(
  (msr): msr is MeasurementEx => 'z' in msr,
  (matched, unmatched) => ({
    matched,
    unmatched: unmatched.map(msr => ({...msr, z: msr.x * msr.y} as MeasurementEx)).cache()
  })
);
// -> {
//      matched:   [ {x: 2, y: 2, value: 15, z: 2}, {x: 4, y: 4, value: 99, z: 4} ],
//      unmatched: [ {x: 1, y: 1, value: 60, z: 1}, {x:3, y:3, value: 06, z: 9} ]
//    }

```

  </details>
  <hr>
</details>

<!-- partitionWhile() -->
<details>
  <summary><samp><b>partitionWhile()</b></samp> - Split items into two sequences, first with items from beginning of sequence while they match a condition and all the rest in the second</summary>
<h3><code>partitionWhile(condition: Condition&lt;T&gt;): [first: Seq&lt;T&gt;, second: Seq&lt;T&gt;] &amp; { first: Seq&lt;T&gt;; second: Seq&lt;T&gt;; }</code></h3>

  <dl>
    <dt>- condition</dt>
    <dd>Function that checks the condition on each item</dd>
    <dt>RETURNS</dt>
    <dd>An object that is both a tuple and with properties:
      <li><code>[first:Seq&lt;T&gt;, second:Seq&lt;T&gt;]</code>  - A Tuple with the <b>first</b> sequence at index 0 and the <b>second</b> sequence at index 1</li>
      <li><code>{first: Seq&lt;T&gt;; second: Seq&lt;T&gt;;}</code>  - An object with properties for <b>first</b> and <b>second</b></li>
    </dd>
  </dl>

<hr>
</details>

<!-- prepend() -->
<details>
  <summary><samp><b>prepend()</b></samp> - Insert one or more sequences at beginning</summary>

<h3><code>prepend(...items: Iterable&lt;T&gt;[]): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>One or more sequences to insert at the beginning</dd>
  </dl>
  <hr>
</details>

<!-- push() -->
<details>
  <summary><samp><b>push()</b></samp> - <small><i>(Like Array.push)</i></small> Appends one or more items at the end of the sequence</summary>

> Same as append()

<h3><code>push(...items: T[]): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Zero or more items to append</dd>
  </dl><hr>  
</details>

<!-- reduce() -->
<details>
  <summary><samp><b>reduce()</b></samp> - <small><i>(Like Array.reduce)</i></small> Reduces the items in the sequence into a single value</summary>

<h3><code>reduce(reducer: (previousValue: T, currentValue: T, currentIndex: number) =&gt; T): T</code></h3>
  <dl>
    <dt>- reducer</dt>
    <dd>Function that takes an accumulated value and the next value in the sequence and return a reduced/accumulated value</dd>
  </dl>

<h3><code>reduce(reducer: (previousValue: T, currentValue: T, currentIndex: number) =&gt; T, initialValue: T): T</code></h3>
<h3><code>reduce&lt;U&gt;>(reducer: (previousValue: U, currentValue: T, currentIndex: number) =&gt; U, initialValue: U): U</code></h3>
  <dl>
    <dt>- initialValue</dt>
    <dd>Initial value start reducing with</dd>
  </dl>
  <hr>
</details>

<!-- reduceRight() -->
<details>
  <summary><samp><b>reduceRight()</b></samp> - <small><i>(Like Array.reduce)</i></small> Reduces the items in the sequence in reverse order, into a single value</summary>

<h3><code>reduceRight(reducer: (previousValue: T, currentValue: T, currentIndex: number) =&gt; T): T</code></h3>
  <dl>
    <dt>- reducer</dt>
    <dd>Function that takes an accumulated value and the next value in the sequence and return a reduced/accumulated value</dd>
  </dl>

<h3><code>reduceRight(reducer: (previousValue: T, currentValue: T, currentIndex: number) =&gt; T, initialValue: T): T</code></h3>
<h3><code>reduceRight&lt;U&gt;>(reducer: (previousValue: U, currentValue: T, currentIndex: number) =&gt; U, initialValue: U): U</code></h3>
  <dl>
    <dt>- initialValue</dt>
    <dd>Initial value start reducing with</dd>
  </dl>
  <hr>
</details>

<!-- remove() -->
<details>
  <summary><samp><b>remove()</b></samp> - Remove items that exist in another sequence</summary>

<h3><code>remove&lt;U = T&gt;(items: Iterable&lt;U&gt;, keySelector?: (item: T | U) =&gt; unknown): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Other items to remove from source sequence</dd>
    <dt>- keySelector?</dt>
    <dd>Function that returns a comparable value from each item, to match by it</dd>
  </dl>

<h3><code>remove&lt;U, KT&gt;(items: Iterable&lt;U&gt;, firstKeySelector: (item: T) =&gt; K, secondKeySelector: (item: U) =&gt; K): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Other items to remove from source sequence</dd>
    <dt>- firstKeySelector</dt>
    <dd>Function that returns a comparable value from each item in the <b>first</b> sequence, to match by it from the second sequence</dd>
    <dt>- secondKeySelector</dt>
    <dd>Function that returns a comparable value from each item in the <b>second</b> sequence, to match by it with items from the first sequence</dd>
  </dl>

  <hr>
</details>

<!-- removeAll() -->
<details>
  <summary><samp><b>removeAll()</b></samp> - Remove <b>all</b> occurrences of items that exist in another sequence</summary>

<h3><code>removeAll&lt;U = T&gt;(items: Iterable&lt;U&gt;, keySelector?: (item: T | U) =&gt; unknown): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Other items to remove from source sequence</dd>
  </dl>

<h3><code>removeAll&lt;U, KT&gt;(items: Iterable&lt;U&gt;, firstKeySelector: (item: T) =&gt; K, secondKeySelector: (item: U) =&gt; K): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Other items to remove from source sequence</dd>
    <dt>- firstKeySelector</dt>
    <dd>Function that returns a comparable value from each item in the <b>first</b> sequence, to match by it from the second sequence</dd>
    <dt>- secondKeySelector</dt>
    <dd>Function that returns a comparable value from each item in the <b>second</b> sequence, to match by it with items from the first sequence</dd>
  </dl>

  <hr>
</details>

<!-- removeFalsy() -->
<details>
  <summary><samp><b>removeFalsy()</b></samp> - Remove all falsy item</summary>

<h3><code>removeFalsy(): Seq&lt;T&gt;</code></h3>
  <hr>
</details>

<!-- removeKeys() -->
<details>
  <summary><samp><b>removeKeys()</b></samp> - Remove <b>all</b> occurrences of items that have their key exists in collection of provided keys</summary>

<h3><code>removeKeys&lt;K&gt;(keys: Iterable&lt;K&gt;, keySelector: (item: T) =&gt; K): Seq&lt;T&gt;</code></h3>
<h3><code>removeKeys&lt;K&gt;(keys: ReadonlySet&lt;K&gt;, keySelector: (item: T) =&gt; K): Seq&lt;T&gt;</code></h3>
<h3><code>removeKeys&lt;K&gt;(keys: ReadonlyMap&lt;K, unknown&gt;, keySelector: (item: T) =&gt; K): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- keys</dt>
    <dd>The keys to remove from source sequence for items having the same key</dd>
    <dt>- keySelector</dt>
    <dd>Returns a key value from the source items that can be checked if exists in the <i>keys</i> parameter.<br>
    </dd>
  </dl>

  <hr>
</details>

<!-- removeNulls() -->
<details>
  <summary><samp><b>removeNulls()</b></samp> - Remove null and undefined values</summary>

<h3><code>removeNulls(): Seq&lt;T&gt;</code></h3>
  <hr>
</details>

<!-- repeat() -->
<details>
  <summary><samp><b>repeat()</b></samp> - Multiply the sequence</summary>

<h3><code>repeat(count: number): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- count</dt>
    <dd>
    Value to multiple the sequence (sequence * count).<br>
    <i>value of <b>1</b> return the same sequence (return sequence * 1)</i>
    </dd>
  </dl>
  <hr>
</details>

<!-- reverse() -->
<details>
  <summary><samp><b>reverse()</b></samp> - <small><i>(Like Array.reverse)</i></small> Reverse the order of the sequence</summary>

<h3><code>reverse(): Seq&lt;T&gt;</code></h3>
  <hr>
</details>

<!-- sameItems() -->
<details>
  <summary><samp><b>sameItems()</b></samp> - Checks that the two sequences have the same items in any order</summary>

<h3><code>sameItems&lt;U = T&gt;(second: Iterable&lt;U&gt;, keySelector?: (item: T | U) =&gt; unknown): boolean</code></h3>
  <dl>
    <dt>- second</dt>
    <dd>The second sequence to check if it has the same items</dd>
    <dt>- keySelector?</dt>
    <dd>
    Function that returns a comparable value from each item, to match by it.<br>
    Commonly used to select by which property to match the items
    </dd>
  </dl>

<h3><code>sameItems&lt;U, K&gt;(second: Iterable&lt;U&gt;, firstKeySelector: (item: T) =&gt; K, secondKeySelector: (item: U) =&gt; K): boolean</code></h3>
  <dl>
    <dt>- firstKeySelector?</dt>
    <dd>Function that returns a comparable value from each item from the source sequence, to match by it.</dd>
    <dt>- secondKeySelector?</dt>
    <dd>Function that returns a comparable value from each item from the second sequence, to match by it.</dd>
  </dl>
  <hr>
</details>

<!-- sameOrderedItems() -->
<details>
  <summary><samp><b>sameOrderedItems()</b></samp> - Checks that the two sequences have the same items in the same order</summary>

<h3><code>sameOrderedItems&lt;K&gt;(second: Iterable&lt;T&gt;, keySelector?: (item: T) =&gt; K): boolean</code></h3>
  <dl>
    <dt>- second</dt>
    <dd>The second sequence to check if it has the same items</dd>
    <dt>- keySelector?</dt>
    <dd>
    Function that returns a comparable value from each item, to match by it.<br>
    Commonly used to select by which property to match the items
    </dd>
  </dl>

<h3><code>sameOrderedItems&lt;U, K&gt;(second: Iterable&lt;U&gt;, firstKeySelector: Selector&lt;T, K&gt;, secondKeySelector: Selector&lt;U, K&gt;): boolean</code></h3>
  <dl>
    <dt>- firstKeySelector?</dt>
    <dd>Function that returns a comparable value from each item from the source sequence, to match by it.</dd>
    <dt>- secondKeySelector?</dt>
    <dd>Function that returns a comparable value from each item from the second sequence, to match by it.</dd>
  </dl>
  <hr>
</details>

<!-- scan() -->
<details>
  <summary><samp><b>scan()</b></samp> - Produces a sequence of cumulative results by applying an operation on each element and the intermediate result</summary>

<h3><code>scan(accumulator: (previousValue: T, currentValue: T, currentIndex: number) => T): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- accumulator</dt>
    <dd>Operation/Transformation applied to the intermediate result and the element</dd>
  </dl>

<h3><code>scan&lt;U&gt;(accumulator: (previousValue: U, currentValue: T, currentIndex: number) => U, initialValue: U): Seq&lt;U&gt;</code></h3>

  <dl>
    <dt>- initialValue</dt>
    <dd>Initial value to start the sequence with</dd>
  </dl>

  <details>
    <summary>Example</summary>

```typescript
const runningTotal = asSeq(getListOfFiles())
  .scan((total, file) => total + file.size, 0)
  .skipFirst() // Skip initial value 0
  .toArray();

console.log(runningTotal);
```
  </details>
<hr>
</details>

<!-- skip() -->
<details>
  <summary><samp><b>skip()</b></samp> - Remove one or more items from beginning of the sequence</summary>

<h3><code>skip(count: number): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- count</dt>
    <dd>Number of items to skip</dd>
  </dl>
  <hr>
</details>

<!-- skipFirst() -->
<details>
  <summary><samp><b>skipFirst()</b></samp> - Remove the first item</summary>

<h3><code>skipFirst(): Seq&lt;T&gt;</code></h3>
  <hr>
</details>

<!-- skipLast() -->
<details>
  <summary><samp><b>skipLast()</b></samp> - Remove one or more items from the end of the sequence</summary>

<h3><code>skipLast(count: number): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- count?</dt>
    <dd>Number of items to skip <i>[default 1]</i></dd>
  </dl>
  <hr>
</details>

<!-- skipWhile() -->
<details>
  <summary><samp><b>skipWhile()</b></samp> - Remove items from beginning of sequence while they match a condition</summary>

<h3><code>skipWhile(condition: Condition&lt;T&gt;): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function that checks the condition on each item</dd>
  </dl>
  <hr>
</details>

<!-- slice() -->
<details>
  <summary><samp><b>slice()</b></samp> - <small><i>(Like Array.slice)</i></small> Returns a section from the sequence</summary>

<h3><code>slice(start: number, end: number): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- start</dt>
    <dd>Index to start taking items from</dd>
    <dt>- end</dt>
    <dd>Upto which index <b>Not Including</b> to take items till. (Can be considered as count)</dd>
  </dl>
  <hr>
</details>

<!-- some() -->
<details>
  <summary><samp><b>some()</b></samp> - <small><i>(Like Array.some)</i></small> Checks if any item matches a condition</summary>

> Alias to `any()`

<h3><code>some(condition: Condition&lt;T&gt;): boolean</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item and returns a truthy or falsy value</dd>
  </dl><hr>
</details>

<!-- sort() -->
<details id="sort">
  <summary><samp><b>sort()</b></samp> - <small><i>(Like Array.sort)</i></small> Sort items by a comparer</summary>

<h3><code>sort(): Seq&lt;T&gt;</code></h3>
Avoid using without a **comparer** since it behaves like Array.sort() which converts the items to strings and compares them.  
Checkout the simplifies versions for sorting <a href="#sorted">sorted()</a>, <a href="#sortBy">sortBy()</a>

<h3><code>sort(comparer: Comparer&lt;T&gt;, opts?: { stable?: boolean; }): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- comparer</dt>
    <dd>
    Function that receives two items from the sequence and compares them.
    </dd>
    <dt>- opts</dt>
    <dd>
    Options that affect the partial sorting
    <dl>
      <dt>- stable</dt>
      <dd>
      Ensure <a href="wikipedia.org/wiki/Sorting_algorithm#Stability">Stable Sorting</a> (By default Partial Sorting is not stable)<br>
      i.e. <code>seq.sort(comparer, {stable: true}).take(10)</code><br>
        or <code>seq.sort(comparer, 10, {stable: true})</code><br>
      </dd>
    </dl>
    </dd>
  </dl>
<h3><code>sort(comparer: Comparer&lt;T&gt;, top: number, opts?: { stable?: boolean; }): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- top</dt>
    <dd>
    How many items to take from the top of the sorted sequence<br>
    - If value is negative, performs reverse sorting.<br>
    - Uses optimized sorting <a href="wikipedia.org/wiki/Partial_sorting">(Partial Sorting)</a><br>
    - Shortcut for <code>sortBy().take()</code>
    </dd>
  </dl>
  <details>
    <summary>Example</summary>

```typescript
const topFiveStudents = students.sort(
  (a, b) => b.grade - a.grade, // Reverse sorting  
  5, // First 5  
  {stabe: true}
);
```    

  </details>
<hr>
</details>

<!-- sortBy() -->
<details name="sortBy">
  <summary><samp><b>sortBy()</b></samp> - Sort items by value produced from each item in the sequence</summary>
  <h3><code>sortBy(valueSelector: (item: T) =&gt; unknown, opts?: { stable?: boolean; }): SortedSeq&lt;T&gt;</code></h3>
  <dl>
    <dt>- valueSelector</dt>
    <dd>
    Function that returns a comparable value from each item, to sort by it<br>
    Commonly used to select by which property to sort the items 
    </dd>
    <dt>- opts</dt>
    <dd>
    Options that affect the partial sorting
    <dl>
      <dt>- stable</dt>
      <dd>
      Ensure <a href="wikipedia.org/wiki/Sorting_algorithm#Stability">Stable Sorting</a> (By default Partial Sorting is not stable)<br>
      i.e. <code>seq.sortBy(x =&gt; x.y, {stable: true}).take(10)</code><br>
        or <code>seq.sortBy(x =&gt; x.y, 10, {stable: true})</code>
      </dd>
    </dl>
    </dd>
  </dl>

<h3><code>sortBy(valueSelector: (item: T) =&gt; unknown, reverse: boolean, opts?: { stable?: boolean; }): SortedSeq&lt;T&gt;</code></h3>
  <dl>
    <dt>- reverse? <i>[Default: false]</i></dt>
    <dd>If <b>true</b>, sort in reverse order</dd>
  </dl>

<h3><code>sortBy(valueSelector: (item: T) =&gt; unknown, top: number, opts?: { stable?: boolean; }): SortedSeq&lt;T&gt;</code></h3>
  <dl>
    <dt>- top</dt>
    <dd>
    How many items to take from the top of the sorted sequence<br>
    - If value is negative, performs reverse sorting.<br>
    - Uses optimized sorting <a href="wikipedia.org/wiki/Partial_sorting">(Partial Sorting)</a><br>
    - Shortcut for <code>sort().take()</code>
    </dd>
  </dl>

  <details>
    <summary>Example</summary>

```typescript
const topFiveSalaries = employees.sortBy(e => e.salary, -5 /* reverse */, {stable: true}).distinct();
```    

  </details>
<hr>  
</details>

<!-- sorted() -->
<details name="sorted">
  <summary><samp><b>sorted()</b></samp> - Returns a sorted sequence according to plain comparison on sequence of primitive values</summary>
  <h3><code>sorted(opts?: { stable?: boolean; }): T extends ComparableType ? Seq&lt;T&gt;: never</code></h3>
  <dl>
    <dt>- opts</dt>
    <dd>
    Options that affect the partial sorting
    <dl>
      <dt>- stable</dt>
      <dd>
      Ensure <a href="wikipedia.org/wiki/Sorting_algorithm#Stability">Stable Sorting</a> (By default Partial Sorting is not stable)<br>
      i.e. <code>seq.sortBy(x =&gt; x.y, {stable: true}).take(10)</code><br>
        or <code>seq.sortBy(x =&gt; x.y, 10, {stable: true})</code>
      </dd>
    </dl>
    </dd>
  </dl>

<h3><code>sorted(reverse: boolean, opts?: { stable?: boolean; }): T extends ComparableType ? Seq&lt;T&gt;: never</code></h3>
  <dl>
    <dt>- reverse? <i>[Default: false]</i></dt>
    <dd>If <b>true</b>, sort in reverse order</dd>
  </dl>

<h3><code>sorted(top: number, opts?: { stable?: boolean; }): T extends ComparableType ? Seq&lt;T&gt;: never</code></h3>
  <dl>
    <dt>- top</dt>
    <dd>
    How many items to take from the top of the sorted sequence<br>
    - If value is negative, performs reverse sorting.<br>
    - Uses optimized sorting <a href="wikipedia.org/wiki/Partial_sorting">(Partial Sorting)</a><br>
    - Shortcut for <code>sort().take()</code>
    </dd>
  </dl>

  <details>
    <summary>Example</summary>

```typescript
years.sorted(true);
```    

  </details>
<hr>  
</details>

<!-- splice() -->
<details>
  <summary><samp><b>splice()</b></samp> - <small><i>(Like Array.toSpliced)</i></small> Returns a new sequence with some elements removed and/or replaced at a given index</summary>

<h3><code>splice(start: number): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- start</dt>
    <dd>Index to start changing (deleting/adding) the sequence<br>
    If negative, then it's relative to end of sequence</dd>
   </dl>
 <h3><code>splice(start: number, deleteCount: number): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- deleteCount</dt>
    <dd>Number of items to remove from <code>start</code><br>
    Use <code>Infinity</code> to delete till end of sequence</dd>
  </dl>
 <h3><code>splice(start: number, deleteCount: number| undefined, ...items: T[]): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Items to add at index of <code>start</code></dd>
  </dl><hr>
</details>

<!-- split() -->
<details>
  <summary><samp><b>split()</b></samp> - Split into several sequences at each item that matches a condition</summary>


<h3><code><h3><code>split(condition: Condition&lt;T&gt;, opts?: { keepSeparator?: 'LeftChunk' | 'SeparateChunk' | 'RightChunk'; maxChunks?: number; }): Seq&lt;Seq&lt;T&gt;&gt;</code></h3></code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function to test each item to determine if to split at that position in the sequence</dd>
    <dt>- opts</dt>
    <dd>Optional options:
      <dl>
        <dt>- keepSeparator</dt>
        <dd>Determine if to keep the item that hits the condition and where to place it.<br>
          'LeftChunk' - Append the separator item to the left chunk.<br>
          'SeparateChunk' - generate additional separated chunk with only the separator item.<br>
          'RightChunk' - Prepend the separator item to the right (next) chunk.
        </dd>
        <dt>- maxChunks</dt>
        <dd>Optionally limits the maximum number of chunks to split to</dd>
      </dl>
    </dd>
  </dl>

<hr>
</details>

<!-- splitAt() -->
<details>
  <summary><samp><b>splitAt()</b></samp> - Split into two sequences at index</summary>

<h3><code>splitAt(index: number): [first: Seq&lt;T&gt;, second: Seq&lt;T&gt;] &amp; {first: Seq&lt;T&gt;, second: Seq&lt;T&gt;}</code></h3>
  <dl>
    <dt>- index</dt>
    <dd>Index to split the sequence at.  taking all the items upto (not including) the item at the index</dd>
    <dt>RETURNS</dt>
    <dd>An object that is both a tuple and with properties:
      <li><code>[first:Seq&lt;T&gt;, second:Seq&lt;T&gt;]</code>  - A Tuple with the <b>first</b> sequence at index 0 and the <b>second</b> sequence at index 1</li>
      <li><code>{first: Seq&lt;T&gt;; second: Seq&lt;T&gt;;}</code>  - An object with properties for <b>first</b> and <b>second</b></li>
    </dd>
  </dl>

<hr>
</details>

<!-- startsWith() -->
<details>
  <summary><samp><b>startsWith()</b></samp> - Determines if the sequence include another sequence at the beginning</summary>

<h3><code>startsWith(items: Iterable&lt;T&gt;, keySelector?: (item: T) =&gt; unknown): boolean</code></h3>

<h3><code>startsWith&lt;U&gt;(items: Iterable&lt;U&gt;, keySelector: (item: T | U) =&gt; unknown): boolean</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>The other sequence to check if exists at the start of the sequence</dd>
    <dt>- keySelector</dt>
    <dd>
    Function that returns a comparable value from each item, to match by it.<br>
    Commonly used to select by which property to match the items
    </dd>
  </dl>

<h3><code>startsWith&lt;U, K&gt;(items: Iterable&lt;U&gt;, firstKeySelector: (item: T) =&gt; K, secondKeySelector: (item: U) =&gt; K): boolean</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Items to check if exists at the start of the source sequence by matching by a key</dd>
    <dt>- firstKeySelector</dt>
    <dd>
    Function that returns a comparable value from each item on the source/main sequence, to match by it.<br>
    Commonly used to select by which property to match the items 
    </dd>
    <dt>- secondKeySelector</dt>
    <dd>
    Function that returns a comparable value from each item on the second sequence (items parameter), to match by it.<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl>

<h3><code>startsWith&lt;U = T&gt;(items: Iterable&lt;U&gt;, {equals}: { equals: (t: T, u: U): unknown; }): boolean</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>Items to check if exists at the start of the source sequence by matching by a key</dd>
    <dt>- equals</dt>
    <dd>
    Function that checks for equality and returns whether the item from source sequence equals to the item from the second sequence (items parameter)
    </dd>
  </dl>

<hr>
</details>

<!-- sum() -->
<details>
  <summary><samp><b>sum()</b></samp> - Returns the sum of values for sequence of numbers</summary>
  <h3><code>sum(): T extends number ? number : never</code></h3>

<h3><code>sum(selector: Selector&lt;T, number&gt;): number</code></h3>
  <dl>
    <dt>- selector</dt>
    <dd>
    Function that return numeric value from each item in the sequence<br>
    Commonly used to select by which property to match the items 
    </dd>
  </dl><hr>  
</details>

<!-- take() -->
<details>
  <summary><samp><b>take()</b></samp> - Keeps/Take only first one or more items from the sequence</summary>

<h3><code>take(count: number): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- count</dt>
    <dd>Number of items to take from the start of the sequence</dd>
  </dl><hr>  
</details>

<!-- takeBy() -->
<details>
  <summary><samp><b>takeBy()</b></samp> - Keep <b>all</b> occurrences of items that have their key exists in collection of provided keys</summary>

<h3><code>takeBy&lt;K&gt;(keys: Iterable&lt;K&gt;, keySelector: (item: T) =&gt; K): Seq&lt;T&gt;</code></h3>
<h3><code>takeBy&lt;K&gt;(keys: ReadonlySet&lt;K&gt;, keySelector: (item: T) =&gt; K): Seq&lt;T&gt;</code></h3>
<h3><code>takeBy&lt;K&gt;(keys: ReadonlyMap&lt;K, unknown&gt;, keySelector: (item: T) =&gt; K): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- keys</dt>
    <dd>The keys to remove from source sequence for items having the same key</dd>
    <dt>- keySelector</dt>
    <dd>Returns a key value from the source items that can be checked if exists in the <i>keys</i> parameter.<br>
    </dd>
  </dl>

  <hr>
</details>

<!-- takeLast() -->
<details>
  <summary><samp><b>takeLast()</b></samp> - Keeps/Take only last one or more items from the end</summary>

<h3><code>takeLast(count: number): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- count</dt>
    <dd>Number of items to take from the end of the sequence</dd>
  </dl><hr>  
</details>

<!-- takeOnly() -->
<details>
  <summary><samp><b>takeOnly()</b></samp> - Takes/Keep only items that existing in another sequence</summary>

<h3><code>takeOnly(items: Iterable&lt;U&gt;, keySelector?: (item: T) =&gt; unknown): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>The second sequence to check to have the same items</dd>
    <dt>- keySelector?</dt>
    <dd>
    Function that returns a comparable value from each item, to match by it.<br>
    Commonly used to select by which property to match the items<br>
    <i>(If not specified, items will be compared to one another)</i>
    </dd>
  </dl>

<h3><code>takeOnly&lt;U = T&gt;(items: Iterable&lt;U&gt;, keySelector: (item: T | U) =&gt; unknown): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>The second sequence to check to have the same items</dd>
    <dt>- keySelector</dt>
    <dd>
    Function that returns a comparable value from each item from source and second sequences, to match by it.<br>
    Commonly used to select by which property to match the items
    </dd>
  </dl>

<h3><code>takeOnly&lt;U, K&gt;(items: Iterable&lt;U&gt;, firstKeySelector: Selector&lt;T, K&gt;, secondKeySelector: Selector&lt;U, K&gt;): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- firstKeySelector</dt>
    <dd>Function that returns a comparable value from each item from the source sequence, to match by it.</dd>
    <dt>- secondKeySelector</dt>
    <dd>Function that returns a comparable value from each item from the second sequence, to match by it.</dd>
  </dl>

  <details>
    <summary>Example</summary>

```typescript
const firstScores = [50, 70, 40, 50, 50, 90];
const secondScores = [10, 50, 90, 70, 50, 90, 30];
const firstThatAlsoInSecond = asSeq(firstScores).takeOnly(secondScores).toArray();
// -> [50, 70, 50, 90]

const oldGroceries = [
  {code: 3, name: 'honey', price: 4.60},
  {code: 2, name: 'salt', price: 0.80},
  {code: 3, name: 'honey', price: 4.60},
  {code: 1, name: 'suger', price: 0.60},
  {code: 10, name: 'apple', price: 3.19}];

const newProceries = [
  {code: 1, name: 'suger', price: 0.62},
  {code: 2, name: 'salt', price: 0.84},
  {code: 1, name: 'suger', price: 0.62},
  {code: 3, name: 'honey', price: 4.99},
  {code: 3, name: 'honey', price: 4.99},
  {code: 3, name: 'honey', price: 4.99},
  {code: 16, name: 'melon', price: 4.50}];

const tryToBuyTheSameThisTime = asSeq(newProceries).takeOnly(oldGroceries, item => item.code);
// -> [ {code: 1, name: 'suger', price: 0.62},
//      {code: 2, name: 'salt', price: 0.84},
//      {code: 3, name: 'honey', price: 4.99},
//      {code: 3, name: 'honey', price: 4.99} ]

const oldGroceriesByName = ['honey', 'salt', 'honey', 'suger', 'apple'];

const tryToBuyTheSameThisTimeAgain = asSeq(newProceries).takeOnly(
  oldGroceriesByName,
  newItem => newItem.name,
  oldItem => oldItem);


```

  </details>

  <hr>
</details>

<!-- takeWhile() -->
<details>
  <summary><samp><b>takeWhile()</b></samp> - Take items from beginning of sequence while they match a condition</summary>

<h3><code>takeWhile(condition: Condition&lt;T&gt;): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- condition</dt>
    <dd>Function that checks the condition on each item</dd>
  </dl>
  <hr>
</details>

<!-- tap() -->
<details>
  <summary><samp><b>tap()</b></samp> - Perform a side effect action on each item when the sequence is iterated</summary>

<h3><code>tap(callback: Selector&lt;T, void&gt;, thisArg?: any): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- callback</dt>
    <dd>Function to call for each item in the sequence</dd>
    <dt>- thisArg</dt>
    <dd><code>this</code> object to bind to the callback</dd>
  </dl><hr>  
</details>

<!-- toArray() -->
<details>
  <summary><samp><b>toArray()</b></samp> - Returns a new array with the items</summary>

<h3><code>toArray(): T[]</code></h3>
  <hr>  
</details>

<!-- toMap() -->
<details>
  <summary><samp><b>toMap()</b></samp> - Return a new Map with the items under a key by a key-selector</summary>

<h3><code>toMap&lt;K, V&gt;(keySelector: Selector&lt;T, K&gt;, valueSelector?: Selector&lt;T, V&gt;, toComparableKey?: ToComparableKey&lt;K&gt;): Map&lt;K, V&gt;</code></h3>
  <dl>
    <dt>- keySelector</dt>
    <dd>
    Function that returns a value from each item, to serve as the key in the Map.<br>
    Commonly used to select by which property to match the items
    </dd>
    <dt>- valueSelector?</dt>
    <dd>Function to map each item to another form</dd>
    <dt>- toComparableKey?</dt>
    <dd>
    Returns a primitive value that can be compared for equality, for the key that produced by the <b>keySelector</b>.<br>
    <small>(In case the key is not a comparable value (i.e. an object or array)</small>
    </dd>
  </dl>
  <hr>  
</details>

<!-- toMapOfOccurrences() -->
<details>
  <summary><samp><b>toMapOfOccurrences()</b></samp> - Counts how many times each item exists in the sequence by key-selector and returns a Map of the occurrences counts</summary>

> It's a simplified version of .groupBy(keySelector).toMap(grp =&gt; grp.key, grp =&gt; grp.length())

<h3><code>`toMapOfOccurrences`&lt;K = T&gt;(keySelector?: Selector&lt;T, K&gt;, toComparableKey?: ToComparableKey&lt;K&gt;): Map&lt;K, number&gt;</code></h3>
  <dl>
    <dt>- keySelector</dt>
    <dd>
    Function that returns a value from each item, to serve as the key in the Map.<br>
    Commonly used to select by which property to match the items
    </dd>
    <dt>- toComparableKey?</dt>
    <dd>
    Returns a primitive value that can be compared for equality, for the key that produced by the <b>keySelector</b>.<br>
    <small>(In case the key is not a comparable value (i.e. an object or array)</small>
    </dd>
  </dl>

  <details>
    <summary>Example</summary>

```typescript
const wordsSeq = asSeq(['I', 'think', 'therefore', 'I', 'am', 'or', 'am', 'I']);
const wordCountMap = wordsSeq.toMapOfOccurrences();
console.log(wordCountMap);
// -> {'I' => 3, 'think' => 1, 'therefore' => 1, 'am' => 2,'or' => 1}

const files = asSeq([
  {name: 'movie1.mp4', time: '2020-01-01', size: 8000000},
  {name: 'movie2.mp4', time: '2020-02-01', size: 5000000},
  {name: 'MOVIE1.mp4', time: '2020-03-01', size: 8000000},
  {name: 'Movie02.mp4', time: '2020-04-01', size: 5000000},
  {name: 'movie_not1.mp4', time: '2020-05-01', size: 12000000,}
]);

const distinctFiles = files.toMapOfOccurrences(f => f.name, name => name.toLocaleLowerCase());
console.log(distinctFiles);
// -> {'movie1.mp4' => 2, 'movie2.mp4' => 2, 'movie_3.mp4' => 1}
```

  </details>
  <hr>  
</details>

<!-- toSet() -->
<details>
  <summary><samp><b>toSet()</b></samp> - Return a new Set with distinct items</summary>

<h3><code>toSet(keySelector: Selector&lt;T, unknown&gt;): Set&lt;T&gt;</code></h3>
  <dl>
    <dt>- keySelector?</dt>
    <dd>
    Function that returns a comparable value from each item, to match by it.<br>
    Commonly used to select by which property to match the items
    </dd>
  </dl>

<h3><code>toSet&lt;V&gt;(keySelector: Selector&lt;T, unknown&gt;, valueSelector: Selector&lt;T, V&gt;): Set&lt;V&gt;</code></h3>
  <dl>
    <dt>- valueSelector</dt>
    <dd>Map each item to another value to put in the Set object</dd>
  </dl>

> This overload is useful instead of performing `seq.distinct(item => item.id).map(item => item.value).toSet()`  
> just do `seq.toSet(item => item.id, item => item.value)`
  <hr>  
</details>

<!-- toString() -->
<details>
  <summary><samp><b>toString()</b></samp> - <small><i>(same as <b>join</b>)</i></small> Converts the sequence into a string</summary>

<h3><code>toString(separator?: string): string</code></h3>
  <dl>
    <dt>- separator? [default: ',' ]</dt>
    <dd>String value to insert between each item when converting to a string</dd>
  </dl>
  <h3><code>toString(opts: { start?: string; separator?: string, end?: string; }): string</code></h3>
  <dl>
    <dt>- opts</dt>
    <dd>
    - start?<br>
    Optional string to put as the start of the resulting string.<br>
    - end?<br>
    Optional string to put as the end of the resulting string.<br>
    </dd>
  </dl>
  <hr>
</details>

<!-- transform() -->
<details>
  <summary><samp><b>transform()</b></samp> - Manipulate the sequence using a custom action</summary>

> Convenient when need to keep fluent methods calls

<h3><code>transform&lt;U = T&gt;(transformer: (seq: Seq&lt;T&gt;) =&gt; Seq&lt;U&gt;): Seq&lt;U&gt;</code></h3>
  <dl>
    <dt>- transformer</dt>
    <dd>Function that accept the current sequence and return a sequence after custom manipulations</dd>
  </dl>
  <details>
    <summary>Example</summary>

```typescript
  // Concat some items from the start of the sequence to its end 
seq.transform(seq => seq.concat(seq.take(10)))
```

  </details>

  <hr>
</details>

<!-- traverseBreadthFirst() -->
<details>
<summary><samp><b>traverseBreadthFirst()</b></samp> - Flatten objects hierarchy/tree by traversing each item and its children in Breadth-First manner</summary>
<h3><code>traverseBreadthFirst(childrenSelector: (item: T, parent: T, depth: number) => Iterable&lt;T&gt;): Seq&lt;T&gt;</code></h3>
<dl>
  <dt>- childrenSelector</dt>
  <dd>
  Function that returns an iterable from each item, to flat it and further traverse its items.
  <dl>
    <dt>- item</dt>
    <dd>The current item being traversed and for which should return a children Iterable</dd>
    <dt>- parent</dt>
    <dd>The parent of the <u>item</u> property - (Will be <b>undefined</b> for the top level items which don't have parents)</dd>
    <dt>- depth</dt>
    <dd>The depth of the item in the hierarchy tree, (staring from zero for the top root items)</dd>
    <dt>RETURN</dt>
    <dd>
    An Iterable with the item's children to keep traversing. The current item being traversed and for which should return a children Iterable.<br>
    <b>* In order not to traverse an item's children, return an empty array [] as the children</b>
    </dd>
  </dl>
  </dd>
</dl>

<h3><code>traverseBreadthFirst(childrenSelector: (item: T, parent: T, depth: number, filteredOut: boolean) => Iterable&lt;T&gt;, filter: (item: T, parent: T, depth: number) => boolean): Seq&lt;T&gt;</code></h3>
<dl>
  <dt>- childrenSelector</dt>
  <dd>
    <dl>
      <dt>- filteredOut</dt>
      <dd>Indicates if this item was filtered-out using the <u>filter</u> function parameter</dd>
    </dl>
  </dd>
  <dt> -filter</dt>
  <dd>
  Function to determine if this items should be included in the resulting sequence or not
    <dl>
      <dt>- item</dt>
      <dd>The current item being traversed and should determine if to include in the resulting sequence or not</dd>
      <dt>- parent</dt>
      <dd>The parent of the <u>item</u> property - (Will be <b>undefined</b> for the top level items which don't have parents)</dd>
      <dt>- depth</dt>
      <dd>The depth of the item in the hierarchy tree, (staring from zero for the top root items)</dd>
      <dt>RETURN</dt>
      <dd>Truthy value - to include this item in the resulting sequence, Falsy value - otherwise</dd>
    </dl>
  </dd>
</dl>
<details>
<summary id="traverse-breadth-first-example">Example</summary>

```typescript
const currentDirectory = process.cwd();

  const projectFilesAndFolders = asSeq([currentDirectory]).traverseBreadthFirst(
    (path, parent, depth, filteredOut) => {
      if (filteredOut) return []; // If path filtered-out don't further traverse it
      if (!fs.statSync(path, {throwIfNoEntry: false})?.isDirectory()) return []; // If path is not a directory (but a file) there are no children
      return asSeq(fs.readdirSync(path)).map(child => path + '/' + child); // Return directoy's content
    },
    
    path => path[path.lastIndexOf('/') + 1] !== '.' // Don't include hidden paths that starts with a dot
    
  ).toArray();

  console.log('Project Files and Folders',projectFilesAndFolders.length, projectFilesAndFolders);
```
</details>
<hr>
</details>

<!-- traverseDepthFirst() -->
<details>
<summary><samp><b>traverseDepthFirst()</b></samp> - Flatten objects hierarchy/tree by traversing each item and its children in Depth-First manner</summary>
<h3><code>traverseDepthFirst(childrenSelector: (item: T, parent: T, depth: number) => Iterable&lt;T&gt;): Seq&lt;T&gt;</code></h3>
<dl>
  <dt>- childrenSelector</dt>
  <dd>
  Function that returns an iterable from each item, to flat it and further traverse its items.
  <dl>
    <dt>- item</dt>
    <dd>The current item being traversed and for which should return a children Iterable</dd>
    <dt>- parent</dt>
    <dd>The parent of the <u>item</u> property - (Will be <b>undefined</b> for the top level items which don't have parents)</dd>
    <dt>- depth</dt>
    <dd>The depth of the item in the hierarchy tree, (staring from zero for the top root items)</dd>
    <dt>RETURN</dt>
    <dd>
    An Iterable with the item's children to keep traversing. The current item being traversed and for which should return a children Iterable.<br>
    <b>* In order not to traverse an item's children, return an empty array [] as the children</b>
    </dd>
  </dl>
  </dd>
</dl>

<h3><code>traverseDepthFirst(childrenSelector: (item: T, parent: T, depth: number, filteredOut: boolean) => Iterable&lt;T&gt;, filter: (item: T, parent: T, depth: number) => boolean): Seq&lt;T&gt;</code></h3>
<dl>
  <dt>- childrenSelector</dt>
  <dd>
    <dl>
      <dt>- filteredOut</dt>
      <dd>Indicates if this item was filtered-out using the <u>filter</u> function parameter</dd>
    </dl>
  </dd>
  <dt> -filter</dt>
  <dd>
  Function to determine if this items should be included in the resulting sequence or not
    <dl>
      <dt>- item</dt>
      <dd>The current item being traversed and should determine if to include in the resulting sequence or not</dd>
      <dt>- parent</dt>
      <dd>The parent of the <u>item</u> property - (Will be <b>undefined</b> for the top level items which don't have parents)</dd>
      <dt>- depth</dt>
      <dd>The depth of the item in the hierarchy tree, (staring from zero for the top root items)</dd>
      <dt>RETURN</dt>
      <dd>Truthy value - to include this item in the resulting sequence, Falsy value - otherwise</dd>
    </dl>
  </dd>
</dl>

> See example of <a href="#traverse-breadth-first-example">traverseBreadthFirst()</a>
<hr>
</details>

<!-- union() -->
<details>
  <summary><samp><b>union()</b></samp> - Returns distinct items from both sequences</summary>

<h3><code>union(second: Iterable&lt;T&gt;, keySelector?: (value: T) =&gt; unknown): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- second</dt>
    <dd>The other items to add</dd>
    <dt>- keySelector</dt>
    <dd>Returns a value that can be compared for equality from each item in both sequences</dd>
  </dl>
  <hr>
</details>

<!-- unionRight() -->
<details>
  <summary><samp><b>unionRight()</b></samp> - Returns distinct items from both sequences by starting with the second sequence and preferring its items as distinct over the source sequence</summary>

<h3><code>union(second: Iterable&lt;T&gt;, keySelector?: (value: T) =&gt; unknown): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- second</dt>
    <dd>The other items to add</dd>
    <dt>- keySelector</dt>
    <dd>Returns a value that can be compared for equality from each item in both sequences</dd>
  </dl>
  <hr>
</details>

<!-- unshift() -->
<details>
  <summary><samp><b>unshift()</b></samp> - <small><i>(Like Array.unshift)</i></small> Add one or more items at the beginning of the sequence</summary>

<h3><code>unshift(...items: T[]): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- items</dt>
    <dd>One or more items to prepend</dd>
  </dl>
  <hr>
</details>

<!-- window() -->
<details>
  <summary><samp><b>window()</b></samp> - Sliding window - Breaks the source sequence into sub-sequences (windows) of a given size</summary>

<h3><code>window(size: number): Seq&lt;Seq&lt;T&gt;&gt;</code></h3>
  <dl>
    <dt>- size</dt>
    <dd>The window size</dd>
  </dl>

<h3><code>window(size: number, step: number): Seq&lt;Seq&lt;T&gt;&gt;</code></h3>
  <dl>
    <dt>- step</dt>
    <dd>The number of items to slide/skip in the source sequence for starting the next window (default: 1)</dd>
  </dl>

<h3><code>window(size: number, opts: { leftOverflow?: boolean; rightOverflow?: boolean; padWith?: T; }): Seq&lt;Seq&lt;T&gt;&gt;</code></h3>
  <dl>
    <dt>- opts</dt>
    <dd>Options to adjust the way the windows are produced
    <dl>
      <dt>- leftOverflow (optional)</dt>
      <dd>Determine if to create windows with fewer items from the beginning of the sequence, starting with only the first item in the first window</dd>
      <dt>- rightOverflow (optional)</dt>
      <dd>Determine if to create windows with partial items at the end of the sequence, gradually producing windows with fewer and fewer items</dd>
      <dt>- padWith (optional)</dt>
      <dd>A value to pad the window when overflow is used, ensuring window size is always as specified</dd>
    </dl>
  </dd>
  </dl>

<h3><code>window(size: number, opts: { exactSize: boolean; }): Seq&lt;Seq&lt;T&gt;&gt;</code></h3>
  <dl>
    <dt>- opts</dt>
    <dd>Options to adjust the way the windows are produced
    <dl>
      <dt>- exactSize</dt>
      <dd>Determine if to take only windows of exactly the given size.  
      In case the source sequence has fewer items than the given window size, no windows are produced and resulting sequence is empty</dd>
  </dl>
  </dd>  
  </dl>

> The following is an illustration how the various options affects the produced windows

```typescript
const seq = asSeq([1, 2, 3, 4, 5]);

seq.window(3);               seq.window(3, 2);          seq.window(100);          seq.window(100, { exactSize: true });
// [                         [                          [                         []
//   [ 1 ,2, 3 ],              [ 1 ,2, 3 ],               [ 1, 2, 3, 4, 5 ]
//      [ 2 ,3 ,4 ],                 [ 3 ,4 ,5 ]        ]
//         [ 3 ,4 ,5 ]       ]
// ]

seq.window(3, { leftOverflow: true });      seq.window(3, { leftOverflow: true, padWidth: 0 });
// [                                        [
//   [ 1 ],                                   [ 0, 0, 1 ],
//   [ 1 ,2 ],                                   [ 0, 1 ,2 ],
//   [ 1 ,2, 3 ],                                   [ 1 ,2, 3 ],
//      [ 2 ,3 ,4 ],                                   [ 2 ,3 ,4 ],
//         [ 3 ,4 ,5 ]                                    [ 3 ,4 ,5 ]
// ]                                        ]

seq.window(3, { rightOverflow: true });     seq.window(3, { rightOverflow: true, padWidth: 0 });
// [                                        [
//   [ 1 ,2, 3 ],                             [ 1 ,2, 3 ],
//      [ 2 ,3 ,4 ],                             [ 2 ,3 ,4 ],
//         [ 3 ,4 ,5 ],                             [ 3 ,4 ,5 ],
//            [ 4 ,5 ],                                [ 4 ,5, 0 ],
//               [ 5 ]                                    [ 5, 0, 0 ]
// ]                                        ]

seq.window(3, { leftOverflow: true, rightOverflow: true });    seq.window(3, { leftOverflow: true, rightOverflow: true, padWidth: 0 });
// [                                                           [
//   [ 1 ],                                                      [ 0, 0, 1 ],
//   [ 1 ,2 ],                                                      [ 0, 1 ,2 ],
//   [ 1 ,2, 3 ],                                                      [ 1 ,2, 3 ],
//      [ 2 ,3 ,4 ],                                                      [ 2 ,3 ,4 ],
//         [ 3 ,4 ,5 ]                                                       [ 3 ,4 ,5 ]
//            [ 4 ,5 ],                                                         [ 4 ,5, 0 ],
//               [ 5 ]                                                             [ 5, 0, 0 ]
// ]                                                           ]
``` 

  <details>
    <summary>Example</summary>

```typescript
const dailyTemperatures = asSeq(loadYearlyTemperatures(2020));

const dailyAvgTemperatureOfLast7Days = dailyTemperatures.window(7) // 7 days window
  .map(sevenDaysWindow => ({
    effectiveDate: sevenDaysWindow.last()!.date,
    averageTemperature: sevenDaysWindow.average(dailyMeasurement => dailyMeasurement.temperature)
   }))
  .toArray();
// Output:
// [ 
//   { effectiveDate: '2020-01-07', averageTemperature: 13 },
//   { effectiveDate: '2020-01-08', averageTemperature: 15 },
//   { effectiveDate: '2020-01-09', averageTemperature: 10 },
//   ...
//   { effectiveDate: '2020-12-31', averageTemperature: 21 },
//   { effectiveDate: '2020-12-30', averageTemperature: 23 },
//   { effectiveDate: '2020-12-29', averageTemperature: 20 },
// ]
```

  </details>
  <hr>
</details>

<!-- with() -->
<details>
  <summary><samp><b>with()</b></samp> - <small><i>(Like Array.with)</i></small> Replaced a value at a given index</summary>

<h3><code>with(index: number, value: &lt;T&gt;): Seq&lt;T&gt;</code></h3>
  <dl>
    <dt>- index</dt>
    <dd>Zero-based index at which to replace the value at</dd>
    <dt>- value</dt>
    <dd>Any value to be assigned to the given index</dd>
  </dl>
  <hr>
</details>

<!-- zip() -->
<details>
  <summary><samp><b>zip()</b></samp> - Returns a sequence that each item is a Tuple with items from each sequence at the same index</summary>

<h3><code>zip&lt;T1, Ts extends any[]&gt;(items: Iterable&lt;T1&gt;, ...moreItems: Iterables&lt;Ts&gt;): Seq&lt;[T, T1, ...Ts]&gt;</code></h3>

  <dl>
    <dt>- items</dt>
    <dd>Other sequence to combine items from</dd>
    <dt>- moreItems</dt>
    <dd>Other sequences to combine items from</dd>
    <dt>RETURNS</dt>
    <dd>
    Sequence of tuples, where each tuple correspond to specific item's index from the source sequence and contains other items from same index in the other sequences<br>
    <small><i>The produces sequence is as short as the shortest sequence</i></small>
    </dd>
  </dl>
  <details>
    <summary>Example</summary>

```typescript
const results1 = [{x: 0, y: 0}, {x: 0, y: 1}, {x: 0, y: 2}, {x: 0, y: 3}, {x: 0, y: 4}];
const results2 = [{x: 1, y: 0}, {x: 1, y: 1}, {x: 1, y: 2}, {x: 1, y: 3}];
const results3 = [{x: 2, y: 0}, {x: 2, y: 1}, {x: 2, y: 2}];
console.log(results1.zip(results2, results3).toArray());
// Output:
// [
//   [{x:0, y:0}, {x:1, y:0}, {x:2, y:0}],
//   [{x:0, y:1}, {x:1, y:1}, {x:2, y:1}],
//   [{x:0, y:2}, {x:1, y:2}, {x:2, y:2}]
// ]
```

  </details>
  <hr>
</details>

<!-- zipAll() -->
<details>
  <summary><samp><b>zipAll()</b></samp> - Like zip() but takes the longest sequence instead of shortest one</summary>

<h3><code>zipAll&lt;T1, Ts extends any[]&gt;(items: Iterable&lt;T1&gt;, ...moreItems: Iterables&lt;Ts&gt; | [...Iterables&lt;Ts&gt;, { defaults?: [T?, T1?, ...Ts] }]): Seq&lt;[T, T1, ...Ts]&gt;</code></h3>

  <dl>
    <dt>- items</dt>
    <dd>Other sequence to combine items from</dd>
    <dt>- moreItems</dt>
    <dd>Other sequences to combine items from</dd>
    <dt>- { defaults? }</dt>
    <dd>Default to use for shorter sequences</dd>
    <dt>RETURNS</dt>
    <dd>
    Sequence of tuples, where each tuple correspond to specific item's index from the source sequence and contains other items from the same index in the other sequences<br>
    <small><i>The produces sequence is as long as the longest sequence</i></small>
    </dd>
  </dl>
  <details>
    <summary>Example</summary>

```typescript
const results1 = [{x: 0, y: 0}, {x: 0, y: 1}, {x: 0, y: 2}, {x: 0, y: 3}, {x: 0, y: 4}];
const results2 = [{x: 1, y: 0}, {x: 1, y: 1}, {x: 1, y: 2}, {x: 1, y: 3}];
const results3 = [{x: 2, y: 0}, {x: 2, y: 1}, {x: 2, y: 2}];
console.log(results1.zipAll(results2, results3, {defaults: [undefined, {x: -1, y: -1}]}).toArray());
// Output:
// [
//   [{x: 0, y: 0}, {x: 1, y: 0}, {x: 2, y: 0}],
//   [{x: 0, y: 1}, {x: 1, y: 1}, {x: 2, y: 1}],
//   [{x: 0, y: 2}, {x: 1, y: 2}, {x: 2, y: 2}],
//   [{x: 0, y: 3}, {x: 1, y: 3}, undefeind],
//   [{x: 0, y: 4}, {x:-1, y: -1}, undefeind]
// ]
```

  </details>
  <hr>
</details>

<!-- zipWithIndex() -->
<details>
  <summary><samp><b>zipWithIndex()</b></samp> - Pairs each item with its index [item, index] (opposite order of entries())</summary>

<h3><code>zipWithIndex&lt;U = T&gt;(startIndex?: number): Seq&lt;[T, number]&gt;</code></h3>
  <dl>
    <dt>- startIndex</dt>
    <dd>Base index value to add to all the indexes (default to zero)</dd>
  </dl>
  <hr>
</details>

### Grouping functionality

groupBy() operation returns a sequence of groups which provides additional functionalities over `seq` interface.

### `GroupedSeq` Interface

Represents an item in a sequence returned by groupBy().   
i.e. `Seq<GroupedSeq<K, T>>`

```typescript
interface GroupedSeq<K, T> extends Seq<T> {
  readonly key: K;
}
```

<!-- key -->
<details>
  <summary><samp><b>key</b></samp> - A value that serves as the group's key</summary>

<h3><code>readonly key: K</code></h3>
</details>
<hr>

### `SeqOfGroups` Interface

Returned by groupBy() on regular sequence.

```typescript
interface SeqOfGroups<K, T> extends Seq<GroupedSeq<K, T>> {
}
```

It's a `Seq<GroupedSeq>` with the following functionalities

<!-- mapInGroup() -->
<details>
  <summary><samp><b>mapInGroup()</b></samp> - Maps each leaf item in already grouped sequence</summary>

<h3><code>mapInGroup&lt;U&gt;(mapFn: (item: T, index: number, key: K) =&gt;): SeqOfGroups&lt;K, U&gt;</code></h3>
  <dl>
    <dt>- mapFn</dt>
    <dd>Mapping function called on each leaf item and returns another desired value</dd>
  </dl>

  <details>
    <summary><small>Example</small></summary>

```typescript
const xyz = asSeq([
  {x: 0, y: 0, z: 0},
  {x: 0, y: 0, z: 1},
  {x: 1, y: 1, z: 0},
  {x: 1, y: 1, z: 1},
  {x: 2, y: 2, z: 0},
  {x: 2, y: 2, z: 1}
]);
const grouped = xyz.groupBy(
  xyz => ({x: xyz.x, y: xyz.y}), // key: {x, y}
  ({x, y}) => x + ',' + y // comparable: "x,y"
);

const formatted = grouped.mapInGroup(({x, y, z}) => `[${x}, ${y}, ${z}]`);
console.log('XYZ Stringify:', formatted.toMap());
// OUTPUT:
// XYZ Stringify: Map(3) {
//   { x: 0, y: 0 } -> [ '[0, 0, 0]', '[0, 0, 1]' ],
//   { x: 1, y: 1 } -> [ '[1, 1, 0]', '[1, 1, 1]' ],
//   { x: 2, y: 2 } -> [ '[2, 2, 0]', '[2, 2, 1]' ]
// }

const distances = grouped.mapInGroup(xyz => (xyz.x ** 2 + xyz.y ** 2 + xyz.z ** 2) ** 0.5);
console.log('XYZ Distances:', distances.toMap());
// OUTPUT:
// XYZ Distances: Map(3) {
//   { x: 0, y: 0 } -> [ 0, 1 ],
//   { x: 1, y: 1 } -> [ 1.4142135623730951, 1.7320508075688772 ],
//   { x: 2, y: 2 } -> [ 2.8284271247461903, 3 ]
// }
```

  </details>
  <hr>
</details>

<!-- thenGroupBy() -->
<details>
  <summary><samp><b>thenGroupBy()</b></samp> - Performs additional sub-grouping of the items</summary>

<h3><code>thenGroupBy&lt;K2&gt;(keySelector: Selector&lt;T, K2&gt;, toComparableKey?: ToComparableKey&lt;K2&gt;): SeqOfMultiGroups&lt;[K, K2], T&gt;</code></h3>
  <dl>
    <dt>- keySelector</dt>
    <dd>
    Function that returns a value served as the subgroup's key.<br>
    Commonly used to select by which property to match the items 
    </dd>
    <dt>- toComparableKey?</dt>
    <dd>
    Returns a primitive value that can be compared for equality for the group's key (string, number, boolean, undefined, null)<br>
    In case the group's key is not a comparable value (i.e. an object or array)
    </dd>
    <dt>RETURNS</dt>
    <dd><code>SeqOfMultiGroups</code>interface which is <code>Seq&lt;MultiGroupedSeq&lt;Key, TValue&gt;&gt;</code>with additional functionalities</dd>
  </dl>

  <details>
    <summary><small>Example</small></summary>

```typescript
const data = asSeq([
  {id: 1, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 2, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 3, x: 1, y: 1, series: 'hits', radius: 10},
  {id: 4, x: 2, y: 2, series: 'hits', radius: 10},
  {id: 5, x: 0, y: 0, series: 'misses', radius: 1},
  {id: 6, x: 1, y: 1, series: 'misses', radius: 5},
  {id: 7, x: 2, y: 2, series: 'misses', radius: 5},
  {id: 8, x: 2, y: 2, series: 'misses', radius: 1}
]);
const groupHierarchy = data
  .groupBy(p => p.series)
  .thenGroupBy(
    p => ({x: p.x, y: p.y}), // key: {x, y}
    ({x, y}) => x + ',' + y) // comparable: "x,y"
  .thenGroupBy(p => p.radius)
  .mapInGroup(p => p.id)
  .toMap();

groupHierarchy.forEach((value, key) => console.log(`"${key}" => `, value));
// OUTPUT:
// "hits" =>  Map(3) {
//     { x: 0, y: 0 } => Map(1) { 1 => [ 1, 2 ] },
//     { x: 1, y: 1 } => Map(1) { 10 => [ 3 ] },
//     { x: 2, y: 2 } => Map(1) { 10 => [ 4 ] }
// }
// "misses" =>  Map(3) {
//     { x: 0, y: 0 } => Map(1) { 1 => [ 5 ] },
//     { x: 1, y: 1 } => Map(1) { 5 => [ 6 ] },
//     { x: 2, y: 2 } => Map(2) { 5 => [ 7 ], 1 => [ 8 ] }
// }
```

  </details>
  <hr>
</details>

<!-- thenGroupBy$() -->
<details>
  <summary><samp><b>thenGroupBy$()</b></samp> - Same as thenGroupBy, but expect key to be an object and makes it comparable using JSON.stringify</summary>

<h3><code>thenGroupBy$&lt;K2 extends object&gt;(keySelector: Selector&lt;T, K2&gt;): SeqOfMultiGroups&lt;[K, K2], T&gt;</code></h3>
  <dl>
    <dt>- keySelector</dt>
    <dd>
    Function that returns an object that serves as the subgroup's key.<br>
    i.e. <code>groupedSeq.thenGroupBy$(user =&gt; ({name: user.name, group: user,group}))</code> 
    </dd>
    <dt>RETURNS</dt>
    <dd><code>SeqOfMultiGroups</code>interface which is <code>Seq&lt;MultiGroupedSeq&lt;Key, TValue&gt;&gt;</code>with additional functionalities</dd>
  </dl>

  <details>
    <summary><small>Example</small></summary>

```typescript
const data = asSeq([
  {id: 1, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 2, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 3, x: 1, y: 1, series: 'hits', radius: 10},
  {id: 4, x: 2, y: 2, series: 'hits', radius: 10},
  {id: 5, x: 0, y: 0, series: 'misses', radius: 1},
  {id: 6, x: 1, y: 1, series: 'misses', radius: 5},
  {id: 7, x: 2, y: 2, series: 'misses', radius: 5},
  {id: 8, x: 2, y: 2, series: 'misses', radius: 1}
]);
const groupHierarchy = data
  .groupBy(p => p.series)
  .thenGroupBy$(p => ({x: p.x, y: p.y}))
  .thenGroupBy(p => p.radius)
  .mapInGroup(p => p.id)
  .toMap();

groupHierarchy.forEach((value, key) => console.log(`"${key}" => `, value));
// OUTPUT:
// "hits" =>  Map(3) {
//     { x: 0, y: 0 } => Map(1) { 1 => [ 1, 2 ] },
//     { x: 1, y: 1 } => Map(1) { 10 => [ 3 ] },
//     { x: 2, y: 2 } => Map(1) { 10 => [ 4 ] }
// }
// "misses" =>  Map(3) {
//     { x: 0, y: 0 } => Map(1) { 1 => [ 5 ] },
//     { x: 1, y: 1 } => Map(1) { 5 => [ 6 ] },
//     { x: 2, y: 2 } => Map(2) { 5 => [ 7 ], 1 => [ 8 ] }
// }
```

  </details>
  <hr>
</details>

<!-- toMap() -->
<details>
  <summary><samp><b>toMap()</b></samp> - Returns a new Map object with groups hierarchy with sub Maps for sub groups and arrays of leaf items)</summary>

<h3><code>toMap(): MapHierarchy&lt;[K], T&gt;</code></h3>
  <dl>
    <dt>RETURNS</dt>
    <dd>
    <code>MapHierarchy</code> type alias for the Map within Map within ... upto Array hierarchy<br>
    i.e. Map&lt;K1, Map&lt;K2, Map&lt;K3, T[]&gt;&gt;&gt;
    </dd>
  </dl>

  <details>
    <summary><small>Example</small></summary>

```typescript
const data = asSeq([
  {id: 1, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 2, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 3, x: 1, y: 1, series: 'hits', radius: 10},
  {id: 4, x: 2, y: 2, series: 'hits', radius: 10},
  {id: 5, x: 0, y: 0, series: 'misses', radius: 1},
  {id: 6, x: 1, y: 1, series: 'misses', radius: 5},
  {id: 7, x: 2, y: 2, series: 'misses', radius: 5},
  {id: 8, x: 2, y: 2, series: 'misses', radius: 1}
]);

const group1: Map<string, Map<{ x: number; y: number; }, number[]>> = data
  .groupBy(p => p.series)
  .thenGroupBy(p => ({x: p.x, y: p.y}))
  .mapInGroup(p => p.id)
  .toMap();

const group2: Map<string, Map<number, Map<number, Map<number, { id: number; }[]>>>> = data
  .groupBy(p => p.series)
  .thenGroupBy(p => p.x)
  .thenGroupBy(p => p.y)
  .thenGroupBy(p => p.radius)
  .mapInGroup(p => ({id: p.id}))
  .toMap();
```

  </details>
  <hr>
</details>

<!-- toObject() -->
<details>
  <summary><samp><b>toObject()</b></samp> - Returns a new Object with properties corresponding to the groups keys and value of each group's items</summary>

> This functionality only works on groups key type of either string or number.  
> So the resulting object properties name will be either string or number

<h3><code>toObject(): ObjectHierarchy&lt;[K], T&gt;</code></h3>
  <dl>
    <dt>RETURNS</dt>
    <dd>
    <code>ObjectHierarchy</code> type alias for the Object within Object within ... hierarchy, upto a value taken from the inner group last item<br>
    i.e. {[key: K1]: {[key: K2]: {[key: K3]: T}}}
    </dd>
  </dl>

  <details>
    <summary><small>Example</small></summary>

```typescript
const data = asSeq([
  {id: 1, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 2, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 3, x: 1, y: 1, series: 'hits', radius: 10},
  {id: 4, x: 2, y: 2, series: 'hits', radius: 10},
  {id: 5, x: 0, y: 0, series: 'misses', radius: 1},
  {id: 6, x: 1, y: 1, series: 'misses', radius: 5},
  {id: 7, x: 2, y: 2, series: 'misses', radius: 5},
  {id: 8, x: 2, y: 2, series: 'misses', radius: 1}
]);

const group1: { [series: string]: { [point: string]: number } } = data
  .groupBy(p => p.series)
  .thenGroupBy(p => `[${p.x},${p.y}]`)
  .mapInGroup(p => p.id)
  .toObject();

const group2: { [series: string]: { [x: number]: { [y: number]: { [radius: number]: { id: number; } } } } } = data
  .groupBy(p => p.series)
  .thenGroupBy(p => p.x)
  .thenGroupBy(p => p.y)
  .thenGroupBy(p => p.radius)
  .mapInGroup(p => ({id: p.id}))
  .toObject();
```

  </details>

<h3><code>toObject(true): ObjectHierarchy&lt;[K], T&gt;</code></h3>
  <dl>
    <dt>- arrayed</dt>
    <dd>Determines that the returned object's inner properties values are array of the inner group's items<br>
    i.e. {[key: K1]: {[key: K2]: {[key: K3]: T[] }}}
    </dd>
  </dl>

  <details>
    <summary><small>Example</small></summary>

```typescript
const data = asSeq([
  {id: 1, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 2, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 3, x: 1, y: 1, series: 'hits', radius: 10},
  {id: 4, x: 2, y: 2, series: 'hits', radius: 10},
  {id: 5, x: 0, y: 0, series: 'misses', radius: 1},
  {id: 6, x: 1, y: 1, series: 'misses', radius: 5},
  {id: 7, x: 2, y: 2, series: 'misses', radius: 5},
  {id: 8, x: 2, y: 2, series: 'misses', radius: 1}
]);

const group1: { [series: string]: { [point: string]: number[] } } = data
  .groupBy(p => p.series)
  .thenGroupBy(p => `[${p.x},${p.y}]`)
  .mapInGroup(p => p.id)
  .toObject(true);

const group2: { [series: string]: { [x: number]: { [y: number]: { [radius: number]: { id: number; }[] } } } } = data
  .groupBy(p => p.series)
  .thenGroupBy(p => p.x)
  .thenGroupBy(p => p.y)
  .thenGroupBy(p => p.radius)
  .mapInGroup(p => ({id: p.id}))
  .toObject(true);
```

  </details>

</details>

<hr>

### `MultiGroupedSeq` Interface

Represents and item in a sequence of multiple groups' hierarchy, returned by thenGroupBy().

```typescript
interface MultiGroupedSeq<Ks extends any[], T> extends Seq<MultiGroupedSeq | GroupedSeq> {
  readonly key: Ks[0];
}
```

<!-- key -->
<details>
  <summary><samp><b>key</b></samp> - A value that serves as the key of the top group</summary>

<h3><code>readonly key: Ks[0]</code></h3>
The type of the key is the first type in a tuple of key-types. The tuple represents all the keys types in the groups' hierarchy.<br>
i.e.

```typescript 
SeqOfMultiGroups<[string, number, number, number, { id: number; }], number>
```

Represents hierarchy of group-by within group-by, where the first type in the tuple of types is the top/current key<br>
<code>[<b><mark>string</mark></b>, <small>number, number, number, { id: number; }</small>]</code><br>
The rest of the types in the tuple, represents each key type in the inner groups
</details>
<hr>

### `SeqOfMultiGroups` Interface

Same functionalities as `SeqOfGroups` but represent a hierarchy of groups.

The Keys type of the entire hierarchy of groups is visible through a tuple of all the keys types, and having the top key-type in the tuple represent the top group

<details>
  <summary>Example</summary>

```typescript
const data = asSeq([
  {id: 1, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 2, x: 0, y: 0, series: 'hits', radius: 1},
  {id: 3, x: 1, y: 1, series: 'hits', radius: 10},
  {id: 4, x: 2, y: 2, series: 'hits', radius: 10},
  {id: 5, x: 0, y: 0, series: 'misses', radius: 1},
  {id: 6, x: 1, y: 1, series: 'misses', radius: 5},
  {id: 7, x: 2, y: 2, series: 'misses', radius: 5},
  {id: 8, x: 2, y: 2, series: 'misses', radius: 1}
]);
const group: SeqOfMultiGroups<[string, number, number, number, { id: number; }], number> = data
  .groupBy(p => p.series)
  .thenGroupBy(p => p.x)
  .thenGroupBy(p => p.y)
  .thenGroupBy(p => p.radius)
  .thenGroupBy(p => ({id: p.id}), key => key.id)
  .mapInGroup(p => p.radius);
;
```

</details>

> The Tuple of [...Keys Types] is an alternative to representing the type as hierarchy of GroupedSeq one inside another
> Meaning, this:
> <pre>SeqOfMultiGroups&lt;[string, number, number, number, { id: number; }], number&gt;</pre>
> is preferred over this:
> <pre><code>Seq&lt;GroupedSeq&lt;string, GroupedSeq&lt;number, GroupedSeq&lt;number, GroupedSeq&lt;number, GroupedSeq<{id: number;}, number>>>>>></code></pre>

<hr>

### Sorting functionality

sortBy() operation returns a sorted sequence that provides additional functionalities over `seq` interface.

### `SortedSeq` Interface

Represents a sorted sequence

<!-- thenSortBy -->
<details>
  <summary><samp><b>thenSortBy</b></samp> - Perform sub sorting on items that considered equals by the current sorting</summary>

<h3><code>thenSortBy&lt;U&gt;(valueSelector: (item: T) =&gt; U, reverse?: boolean): SortedSeq&lt;T&gt;</code></h3>
  <dl>
    <dt>- valueSelector</dt>
    <dd>
    Function that returns a comparable value from each item, to sort by it<br>
    Commonly used to select by which property to sort the items 
    </dd>
    <dt>- reverse? <i>[Default: false]</i></dt>
    <dd>If <b>true</b>, sort in reverse order</dd>
  </dl>
</details>
<hr>

### Factories

| Function | Description                                                                                                                                                                                                                                  |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| asSeq    | Creates a sequence by wrapping one or more Iterable objects (Array, Generator function)<br/><samp>asSeq&lt;T&gt;(...items: Iterable&lt;T&gt;[]): Seq&lt;T&gt;<br/>asSeq&lt;T&gt;(generator: () =&gt; Iterator&lt;T&gt;): Seq&lt;T&gt;</samp> |
| empty    | Creates an empty sequence based on anonymous Typescript Type                                                                                                                                                                                 |
| range    | Creates a sequence for a range of numbers                                                                                                                                                                                                    |
| indexes  | Creates a sequence for range of numbers starting from zero                                                                                                                                                                                   |
| repeat   | Creates a sequence filled with repeated value                                                                                                                                                                                                |
| random   | Creates infinite sequence of random numbers                                                                                                                                                                                                  |

### Utility Types

#### `type Condition<T> = (x: T, index: number) => unknown`

Function that accepts an item, and its index, and return a truthy or falsy value

#### `type Selector<T, U> = (x: T, index: number) => U`

Function that convert a value to another (or return itself)   
Commonly used to *select* a property from an item

#### `type Comparer<T> = (a: T, b: T) => number`

Function that compares two values by returning zero if they are equal, or positive number if first value is greater than
the second, otherwise negative number

#### `type ComparableType = string | number | boolean | undefined | null`

Union of primitive types that can be compared or used as a key in Map object.

#### `type ToComparableKey<T> = (x: T) => ComparableType`

Function that convert a value to another comparable type, so it could be used in Map object.

#### `type MapHierarchy<Ks extends any[], T> = ...`

Used as a return type of `GroupedSeq.toMap()` in order to expand a tuple of types [...Ks] into hierarchy of Map<K, V>
within Map<K, V> within Map... for each Type in the tuple.   
The last type in the tuple is represented as an array<T> of that type within the most inner Map<K, T[]>   
i.e. `Map<K1, Map<K2, Map<K3, T[]>>>`

#### `type Iterables<Ts extends any[]> = { [k in keyof Ts]: Iterable<Ts[k]>`

Used by `Seq.zip()` as Rest parameters of Iterables. In which, each Iterable can have different generic type

#### `type FlatSeq<Arr, Depth extends number> = ...`

Represent a flattened sequence. This is the equivalent to Typescript Array.flat(): `FlatArray`

### Optimized Mode

There is an optimization mode (disabled by default) that optimize some functionalities in certain conditions.  
It assumes no side effects are performed (especially through map() ). for side effect should use tap().  
To use the optimized mode either:

```ts
import {asSeq, Seq} from '@barakbbn/just-a-seq/optimized';
```  

Or enable global optimization flag as follows:

```ts
import {asSeq, Seq} from '@barakbbn/just-a-seq';

Seq.enableOptimization = true;
```

If witnessing some mis-behaviours in optimized mode,  
It is probably since relying on behaviours that optimization mode do shortcuts for.  
In that case either switch to non-optimized mode, or consider adjusting the code.

Examples

```ts
import {asSeq, Seq} from '@barakbbn/just-a-seq/optimized';

let students = loadStudents();
let gotTopGrade = false;

// DON'T
students = students.map(s => {
  if (s.grade === 100) gotTopGrade = true; // Side Effect
  return s;
});

// DO
students = students.tap(s => gotTopGrade |= (s.grade === 100));

processStudents(students);
```

```ts
import {random, Seq} from '@barakbbn/just-a-seq/optimized';

class PointsComponent {
  points: Seq<{ x: number; y: number; }>;
  samePoints = 0;

  constructor() {
    const points = this.loadPoints();

    this.points = asSeq(points).sort((a, b) => {
      const comparable = (a.x - b.x) || (a.y - b.y);
      if (comparable === 0) samePoints++; // Side Effect
      return comparable;
    });
    // The comparer function is not guranteed to run in optimization mode, in case a re-sort is performed.
    // In that case don't use optimized mode. i.e. import {asSeq, random} from '@barakbbn/just-a-seq';
  }

  onUserSelectedPoint(selectedPoint: { x: number; y: number; }) {
    if (!this.points.includes(selectedPoint)) { // Optimization-mode might skip the sorting
      this.points = this.points.push(selectedPoint);
    }
    console.log('Total Points:', this.points.count()); // Optimization-mode might skip the sorting
  }
}
```

### Difference among actions that involve two sequences

|     **Left** | **0** | **0** | **1** | **1** | **2** | **3** |       | **4** | **4** |       |       |       |
|-------------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|    **Right** | **0** | **0** |       |       |       | **3** | **3** | **4** |       | **5** | **5** | **6** |
|         diff |       |       |  `1`  |  `1`  |  `2`  |       |       |       |       |  `5`  |  `5`  |  `6`  |
| diffDistinct |       |       |  `1`  |       |  `2`  |       |       |       |       |  `5`  |       |  `6`  |
|    innerJoin | `0.0` | `0.0` | `0.0` | `0.0` |       | `3.3` | `3.3` | `4.4` | `4.4` |       |       |       | |
|    intersect |  `0`  |       |       |       |       |  `3`  |       |  `4`  |
|       remove |       |       |  `1`  |  `1`  |  `2`  |       |       |       |  `4`  |
|    removeAll |       |       |  `1`  |  `1`  |  `2`  |
|     takeOnly |  `0`  |  `0`  |       |       |       |  `3`  |       |  `4`  |
|        union |  `0`  |       |  `1`  |       |  `2`  |  `3`  |       |  `4`  |       |  `5`  |       |  `6`  |


