
#### Code refactoring  <sup>[jetbrains.com](https://www.jetbrains.com/help/idea/refactoring-source-code.html)</sup>

_[Refactoring](https://en.wikipedia.org/wiki/Code_refactoring) is a process of improving your source code without creating a new functionality. Refactoring helps you keep your code solid , [dry](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself), and easy to maintain._

-----
-----


[**Refactoring.Guru**](https://refactoring.guru/) makes it easy for you to discover everything you need to know about refactoring, design patterns, SOLID principles, and other smart programming topics.

#### Refactoring

| **Diagrammatic** _refers to something represented with diagrams._  | **Theoretical** _refers to something based on theory or abstract reasoning._ |
| :-- | :-- |
| ![image](https://github.com/user-attachments/assets/03a779b1-a876-4b7d-874c-f678a0e9922a) | **Refactoring** _is a systematic process of improving code without creating new functionality. Refactoring transforms a mess into clean code and simple design._ <br/><br/><br/>**Why Refactor?**<br/>The more lines found in a method, the harder it’s to figure out what the method does. This is the main reason for this refactoring.<br/>_Besides eliminating rough edges in your code, extracting methods is also a step in many other refactoring approaches._ |

**[Refactoring Process](https://refactoring.guru/refactoring/how-to)** Performing refactoring step-by-step and running tests after each change are key elements of refactoring that make it predictable and safe.<br/>_Refactoring should be done as a series of small changes, each of which makes the existing code slightly better while still leaving the program in working order._

Checklist of refactoring done right way
- [x] The code should become cleaner.
- [x] New functionality shouldn’t be created during refactoring.
- [x] All existing tests must pass after refactoring. Use [BDD-style](https://refactoring.guru/refactoring/bdd) tests.

<details>
  <summary>Code Smells</summary>

Code smells are indicators of problems that can be addressed during refactoring. Code smells are easy to spot and fix, but they may be just symptoms of a deeper problem with code.

| **Diagrammatic** representation | **Theoretical** _refers to something based on theory or abstract reasoning._ |
| :-- | :-- |
| ![image](https://github.com/user-attachments/assets/9066569f-9425-493a-b783-389933599ee3) |  [**Bloaters**](https://refactoring.guru/refactoring/smells/bloaters) _are code, methods and classes that have increased to such gargantuan proportions that they are hard to work with. Usually these smells do not crop up right away, rather they accumulate over time as the program evolves (and especially when nobody makes an effort to eradicate them)._<br/><br/><ul><li> [**Long Method**](https://refactoring.guru/smells/long-method) _A method contains too many lines of code. Generally, any method longer than ten lines should make you start asking questions._<li> [**Large Class**](https://refactoring.guru/smells/large-class) _A class contains many_ <code>fields/methods/lines</code> _of code._<li> [**Primitive Obsession**](https://refactoring.guru/smells/primitive-obsession) <ul><li> Use of primitives instead of small objects for simple tasks (such as currency, ranges, special strings for phone numbers, etc.)<li> Use of constants for coding information (such as a <code>constant USER_ADMIN_ROLE = 1</code> for referring to users with administrator rights.) <li>Use of string constants as field names for use in data arrays.</ul> <li>[**Long Parameter List**](https://refactoring.guru/smells/long-parameter-list) _More than three or four parameters for a method._<li>[**Data Clumps**](https://refactoring.guru/smells/data-clumps) _Sometimes different parts of the code contain identical groups of variables (such as parameters for connecting to a database). These clumps should be turned into their own classes._ </ul> |
| ![image](https://github.com/user-attachments/assets/c806facd-9c4a-41cc-83ba-122300c3f19a) | [**Object-Orientation Abusers**](https://refactoring.guru/refactoring/smells/oo-abusers) _All these smells are incomplete or incorrect application of object-oriented programming principles._<br/><br/><ul><li> [Switch Statements](https://refactoring.guru/smells/switch-statements) You have a complex <code>switch operator</code> or <code>sequence of if statements</code>.<li> [Temporary Field](https://refactoring.guru/smells/temporary-field) Temporary fields get their values (and thus are needed by objects) only under certain circumstances. Outside of these circumstances, they’re empty.<li> [Refused Bequest](https://refactoring.guru/smells/refused-bequest) If a subclass uses only some of the methods and properties inherited from its parents, the hierarchy is off-kilter. The unneeded methods may simply go unused or be redefined and give off exceptions.<li> [**Alternative Classes with Different Interfaces**](https://refactoring.guru/smells/alternative-classes-with-different-interfaces) Two classes perform identical functions but have different method names.</ul> |
| ![image](https://github.com/user-attachments/assets/7d56023f-d3fe-4924-b47b-95b521bdd1e4) | [**Change Preventers**](https://refactoring.guru/refactoring/smells/change-preventers) _These smells mean that if you need to change something in one place in your code, you have to make many changes in other places too. Program development becomes much more complicated and expensive as a result._ <br/><br/><ul><li> [Divergent Change](https://refactoring.guru/smells/divergent-change) _You find yourself having to change many unrelated methods when you make changes to a class. For example, when adding a new product type you have to change the methods for finding, displaying, and ordering products._<li> [Shotgun Surgery](https://refactoring.guru/smells/shotgun-surgery) _Making any modifications requires that you make many small changes to many different classes._ <li> [Parallel Inheritance Hierarchies](https://refactoring.guru/smells/parallel-inheritance-hierarchies) _Whenever you create a subclass for a class, you find yourself needing to create a subclass for another class._</ul> |
| ![image](https://github.com/user-attachments/assets/46e3580d-ccc0-4f5c-a43e-77c9c08292e2) | [**Dispensables**](https://refactoring.guru/refactoring/smells/dispensables) A dispensable is something pointless and unneeded whose absence would make the code cleaner, more efficient and easier to understand.<br/><br/><ul><li> [Comments](https://refactoring.guru/smells/comments) A method is filled with explanatory comments.<li> [Duplicate Code](https://refactoring.guru/smells/duplicate-code) Two code fragments look almost identical.<li> [Lazy Class](https://refactoring.guru/smells/lazy-class) Understanding and maintaining classes always costs time and money. So if a class doesn’t do enough to earn your attention, it should be deleted.<li> [Data Class](https://refactoring.guru/smells/data-class) A data class refers to a class that contains only fields and crude methods for accessing them (getters and setters). These are simply containers for data used by other classes. These classes don’t contain any additional functionality and can’t independently operate on the data that they own.<li> [Dead Code](https://refactoring.guru/smells/dead-code) A variable, parameter, field, method or class is no longer used (usually because it’s obsolete).<li> [Speculative Generality](https://refactoring.guru/smells/speculative-generality) There’s an unused class, method, field or parameter.</ul> |
| ![image](https://github.com/user-attachments/assets/accdd972-6af8-48df-86e5-ba0476680503) | [**Couplers**](https://refactoring.guru/refactoring/smells/couplers) All the smells in this group contribute to excessive coupling between classes or show what happens if coupling is replaced by excessive delegation.<br/><br/><ul><li> [Feature Envy](https://refactoring.guru/smells/feature-envy) A method accesses the data of another object more than its own data.<li> [Inappropriate Intimacy](https://refactoring.guru/smells/inappropriate-intimacy) One class uses the internal fields and methods of another class.<li> [Message Chains](https://refactoring.guru/smells/message-chains) In code you see a series of calls resembling <code>$a->b()->c()->d()</code><li> [Middle Man](https://refactoring.guru/smells/middle-man) If a class performs only one action, delegating work to another class, why does it exist at all?</ul> |

</details>

<details>
  <summary>Refactoring Techniques</summary>

Refactoring techniques describe actual refactoring steps. Most refactoring techniques have their pros and cons. Therefore, each refactoring should be properly motivated and applied with caution.

> :+1: Composing Methods

| **Diagrammatic** representation | **Theoretical** _refers to something based on theory or abstract reasoning._ |
| :-- | :-- |
| ![image](https://github.com/user-attachments/assets/f7129d03-58ee-40ab-91ee-e9ff69efb75d) | [**Composing Methods**](https://refactoring.guru/refactoring/techniques/composing-methods) Much of refactoring is devoted to correctly composing methods. In most cases, excessively long methods are the root of all evil. The vagaries of code inside these methods conceal the execution logic and make the method extremely hard to understand—and even harder to change.<br/>The refactoring techniques in this group streamline methods, remove code duplication, and pave the way for future improvements. |

<table>
  <tr>
    <th>Problem</th>
    <th>Solution</th>
  </tr>

<tr><td colspan="2"><a href="https://refactoring.guru/extract-method">Extract Method</a></td></tr>
<tr>

<td>You have a code fragment that can be grouped together.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 227.333px;"><span class="cm-type">void</span> <span class="cm-def">printOwing</span>() {
  <span class="cm-variable">printBanner</span>();

  <span class="cm-comment">// Print details.</span>
  <span class="cm-variable">System</span>.<span class="cm-variable">out</span>.<span class="cm-variable">println</span>(<span class="cm-string">"name: "</span> <span class="cm-operator">+</span> <span class="cm-variable">name</span>);
  <span class="cm-variable">System</span>.<span class="cm-variable">out</span>.<span class="cm-variable">println</span>(<span class="cm-string">"amount: "</span> <span class="cm-operator">+</span> <span class="cm-variable">getOutstanding</span>());
}</pre></td>
<td>Move this code to a separate new method (or function) and replace the old code with a call to the method.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 227.333px;"><span class="cm-type">void</span> <span class="cm-def">printOwing</span>() {
  <span class="cm-variable">printBanner</span>();
  <span class="cm-variable">printDetails</span>(<span class="cm-variable">getOutstanding</span>());
}

<span class="cm-type">void</span> <span class="cm-def">printDetails</span>(<span class="cm-type">double</span> <span class="cm-variable">outstanding</span>) {
  <span class="cm-variable">System</span>.<span class="cm-variable">out</span>.<span class="cm-variable">println</span>(<span class="cm-string">"name: "</span> <span class="cm-operator">+</span> <span class="cm-variable">name</span>);
  <span class="cm-variable">System</span>.<span class="cm-variable">out</span>.<span class="cm-variable">println</span>(<span class="cm-string">"amount: "</span> <span class="cm-operator">+</span> <span class="cm-variable">outstanding</span>);
}</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/inline-method">Inline Method</a></td></tr>
<tr>

<td>When a method body is more obvious than the method itself, use this technique.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 227.333px;"><span class="cm-keyword">class</span> <span class="cm-def">PizzaDelivery</span> {
  <span class="cm-comment">// ...</span>
  <span class="cm-type">int</span> <span class="cm-variable">getRating</span>() {
    <span class="cm-keyword">return</span> <span class="cm-variable">moreThanFiveLateDeliveries</span>() <span class="cm-operator">?</span> <span class="cm-number">2</span> : <span class="cm-number">1</span>;
  }
  <span class="cm-type">boolean</span> <span class="cm-variable">moreThanFiveLateDeliveries</span>() {
    <span class="cm-keyword">return</span> <span class="cm-variable">numberOfLateDeliveries</span> <span class="cm-operator">&gt;</span> <span class="cm-number">5</span>;
  }
}</pre></td>
<td>Replace calls to the method with the method’s content and delete the method itself.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 227.333px;"><span class="cm-keyword">class</span> <span class="cm-def">PizzaDelivery</span> {
  <span class="cm-comment">// ...</span>
  <span class="cm-type">int</span> <span class="cm-variable">getRating</span>() {
    <span class="cm-keyword">return</span> <span class="cm-variable">numberOfLateDeliveries</span> <span class="cm-operator">&gt;</span> <span class="cm-number">5</span> <span class="cm-operator">?</span> <span class="cm-number">2</span> : <span class="cm-number">1</span>;
  }
}</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/extract-variable">Extract Variable</a></td></tr>
<tr>
<td>You have an expression that’s hard to understand.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 227.333px;"><span class="cm-type">void</span> <span class="cm-def">renderBanner</span>() {
  <span class="cm-keyword">if</span> ((<span class="cm-variable">platform</span>.<span class="cm-variable">toUpperCase</span>().<span class="cm-variable">indexOf</span>(<span class="cm-string">"MAC"</span>) <span class="cm-operator">&gt;</span> <span class="cm-operator">-</span><span class="cm-number">1</span>) <span class="cm-operator">&amp;&amp;</span>
       (<span class="cm-variable">browser</span>.<span class="cm-variable">toUpperCase</span>().<span class="cm-variable">indexOf</span>(<span class="cm-string">"IE"</span>) <span class="cm-operator">&gt;</span> <span class="cm-operator">-</span><span class="cm-number">1</span>) <span class="cm-operator">&amp;&amp;</span>
        <span class="cm-variable">wasInitialized</span>() <span class="cm-operator">&amp;&amp;</span> <span class="cm-variable">resize</span> <span class="cm-operator">&gt;</span> <span class="cm-number">0</span> )
  {
    <span class="cm-comment">// do something</span>
  }
}</pre></td>
<td>Place the result of the expression or its parts in separate variables that are self-explanatory.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 227.333px;"><span class="cm-type">void</span> <span class="cm-def">renderBanner</span>() {
  <span class="cm-keyword">final</span> <span class="cm-type">boolean</span> <span class="cm-variable">isMacOs</span> <span class="cm-operator">=</span> <span class="cm-variable">platform</span>.<span class="cm-variable">toUpperCase</span>().<span class="cm-variable">indexOf</span>(<span class="cm-string">"MAC"</span>) <span class="cm-operator">&gt;</span> <span class="cm-operator">-</span><span class="cm-number">1</span>;
  <span class="cm-keyword">final</span> <span class="cm-type">boolean</span> <span class="cm-variable">isIE</span> <span class="cm-operator">=</span> <span class="cm-variable">browser</span>.<span class="cm-variable">toUpperCase</span>().<span class="cm-variable">indexOf</span>(<span class="cm-string">"IE"</span>) <span class="cm-operator">&gt;</span> <span class="cm-operator">-</span><span class="cm-number">1</span>;
  <span class="cm-keyword">final</span> <span class="cm-type">boolean</span> <span class="cm-variable">wasResized</span> <span class="cm-operator">=</span> <span class="cm-variable">resize</span> <span class="cm-operator">&gt;</span> <span class="cm-number">0</span>;

  <span class="cm-keyword">if</span> (<span class="cm-variable">isMacOs</span> <span class="cm-operator">&amp;&amp;</span> <span class="cm-variable">isIE</span> <span class="cm-operator">&amp;&amp;</span> <span class="cm-variable">wasInitialized</span>() <span class="cm-operator">&amp;&amp;</span> <span class="cm-variable">wasResized</span>) {
    <span class="cm-comment">// do something</span>
  }
}</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/inline-temp">Inline Temp</a></td></tr>
<tr>
<td>You have a temporary variable that’s assigned the result of a simple expression and nothing more.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 127.333px;"><span class="cm-type">boolean</span> <span class="cm-def">hasDiscount</span>(<span class="cm-variable">Order</span> <span class="cm-variable">order</span>) {
  <span class="cm-type">double</span> <span class="cm-variable">basePrice</span> <span class="cm-operator">=</span> <span class="cm-variable">order</span>.<span class="cm-variable">basePrice</span>();
  <span class="cm-keyword">return</span> <span class="cm-variable">basePrice</span> <span class="cm-operator">&gt;</span> <span class="cm-number">1000</span>;
}</pre></td>
<td>Replace the references to the variable with the expression itself.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 127.333px;"><span class="cm-type">boolean</span> <span class="cm-def">hasDiscount</span>(<span class="cm-variable">Order</span> <span class="cm-variable">order</span>) {
  <span class="cm-keyword">return</span> <span class="cm-variable">order</span>.<span class="cm-variable">basePrice</span>() <span class="cm-operator">&gt;</span> <span class="cm-number">1000</span>;
}</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/replace-temp-with-query">Replace Temp with Query</a></td></tr>
<tr>
<td>You place the result of an expression in a local variable for later use in your code.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 252px;"><span class="cm-type">double</span> <span class="cm-def">calculateTotal</span>() {
  <span class="cm-type">double</span> <span class="cm-variable">basePrice</span> <span class="cm-operator">=</span> <span class="cm-variable">quantity</span> <span class="cm-operator">*</span> <span class="cm-variable">itemPrice</span>;
  <span class="cm-keyword">if</span> (<span class="cm-variable">basePrice</span> <span class="cm-operator">&gt;</span> <span class="cm-number">1000</span>) {
    <span class="cm-keyword">return</span> <span class="cm-variable">basePrice</span> <span class="cm-operator">*</span> <span class="cm-number">0.95</span>;
  }
  <span class="cm-keyword">else</span> {
    <span class="cm-keyword">return</span> <span class="cm-variable">basePrice</span> <span class="cm-operator">*</span> <span class="cm-number">0.98</span>;
  }
}</pre></td>
<td>Move the entire expression to a separate method and return the result from it. Query the method instead of using a variable. Incorporate the new method in other methods, if necessary.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 252px;"><span class="cm-type">double</span> <span class="cm-def">calculateTotal</span>() {
  <span class="cm-keyword">if</span> (<span class="cm-variable">basePrice</span>() <span class="cm-operator">&gt;</span> <span class="cm-number">1000</span>) {
    <span class="cm-keyword">return</span> <span class="cm-variable">basePrice</span>() <span class="cm-operator">*</span> <span class="cm-number">0.95</span>;
  }
  <span class="cm-keyword">else</span> {
    <span class="cm-keyword">return</span> <span class="cm-variable">basePrice</span>() <span class="cm-operator">*</span> <span class="cm-number">0.98</span>;
  }
}
<span class="cm-type">double</span> <span class="cm-def">basePrice</span>() {
  <span class="cm-keyword">return</span> <span class="cm-variable">quantity</span> <span class="cm-operator">*</span> <span class="cm-variable">itemPrice</span>;
}</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/split-temporary-variable">Split Temporary Variable</a></td></tr>
<tr>
<td>You have a local variable that’s used to store various intermediate values inside a method (except for cycle variables).<pre class="code cm-s-default CodeMirror" lang="java" style="height: 127.333px;"><span class="cm-type">double</span> <span class="cm-variable">temp</span> <span class="cm-operator">=</span> <span class="cm-number">2</span> <span class="cm-operator">*</span> (<span class="cm-variable">height</span> <span class="cm-operator">+</span> <span class="cm-variable">width</span>);
<span class="cm-variable">System</span>.<span class="cm-variable">out</span>.<span class="cm-variable">println</span>(<span class="cm-variable">temp</span>);
<span class="cm-variable">temp</span> <span class="cm-operator">=</span> <span class="cm-variable">height</span> <span class="cm-operator">*</span> <span class="cm-variable">width</span>;
<span class="cm-variable">System</span>.<span class="cm-variable">out</span>.<span class="cm-variable">println</span>(<span class="cm-variable">temp</span>);</pre></td>
<td>Use different variables for different values. Each variable should be responsible for only one particular thing.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 127.333px;"><span class="cm-keyword">final</span> <span class="cm-type">double</span> <span class="cm-variable">perimeter</span> <span class="cm-operator">=</span> <span class="cm-number">2</span> <span class="cm-operator">*</span> (<span class="cm-variable">height</span> <span class="cm-operator">+</span> <span class="cm-variable">width</span>);
<span class="cm-variable">System</span>.<span class="cm-variable">out</span>.<span class="cm-variable">println</span>(<span class="cm-variable">perimeter</span>);
<span class="cm-keyword">final</span> <span class="cm-type">double</span> <span class="cm-variable">area</span> <span class="cm-operator">=</span> <span class="cm-variable">height</span> <span class="cm-operator">*</span> <span class="cm-variable">width</span>;
<span class="cm-variable">System</span>.<span class="cm-variable">out</span>.<span class="cm-variable">println</span>(<span class="cm-variable">area</span>);</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/remove-assignments-to-parameters">Remove Assignments to Parameters</a></td></tr>
<tr>
<td>Some value is assigned to a parameter inside method’s body.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 187.333px;"><span class="cm-type">int</span> <span class="cm-def">discount</span>(<span class="cm-type">int</span> <span class="cm-variable">inputVal</span>, <span class="cm-type">int</span> <span class="cm-variable">quantity</span>) {
  <span class="cm-keyword">if</span> (<span class="cm-variable">quantity</span> <span class="cm-operator">&gt;</span> <span class="cm-number">50</span>) {
    <span class="cm-variable">inputVal</span> <span class="cm-operator">-=</span> <span class="cm-number">2</span>;
  }
  <span class="cm-comment">// ...</span>
}</pre></td>
<td>Use a local variable instead of a parameter.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 187.333px;"><span class="cm-type">int</span> <span class="cm-def">discount</span>(<span class="cm-type">int</span> <span class="cm-variable">inputVal</span>, <span class="cm-type">int</span> <span class="cm-variable">quantity</span>) {
  <span class="cm-type">int</span> <span class="cm-variable">result</span> <span class="cm-operator">=</span> <span class="cm-variable">inputVal</span>;
  <span class="cm-keyword">if</span> (<span class="cm-variable">quantity</span> <span class="cm-operator">&gt;</span> <span class="cm-number">50</span>) {
    <span class="cm-variable">result</span> <span class="cm-operator">-=</span> <span class="cm-number">2</span>;
  }
  <span class="cm-comment">// ...</span>
}</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/replace-method-with-method-object">Replace Method with Method Object</a></td></tr>
<tr>
<td>You have a long method in which the local variables are so intertwined that you can’t apply Extract Method.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 467.333px;"><span class="cm-keyword">class</span> <span class="cm-def">Order</span> {
  <span class="cm-comment">// ...</span>
  <span class="cm-keyword">public</span> <span class="cm-type">double</span> <span class="cm-variable">price</span>() {
    <span class="cm-type">double</span> <span class="cm-variable">primaryBasePrice</span>;
    <span class="cm-type">double</span> <span class="cm-variable">secondaryBasePrice</span>;
    <span class="cm-type">double</span> <span class="cm-variable">tertiaryBasePrice</span>;
    <span class="cm-comment">// Perform long computation.</span>
  }
}</pre></td>
<td>Transform the method into a separate class so that the local variables become fields of the class. Then you can split the method into several methods within the same class.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 467.333px;"><span class="cm-keyword">class</span> <span class="cm-def">Order</span> {
  <span class="cm-comment">// ...</span>
  <span class="cm-keyword">public</span> <span class="cm-type">double</span> <span class="cm-variable">price</span>() {
    <span class="cm-keyword">return</span> <span class="cm-keyword">new</span> <span class="cm-variable">PriceCalculator</span>(<span class="cm-keyword">this</span>).<span class="cm-variable">compute</span>();
  }
}

<span class="cm-keyword">class</span> <span class="cm-def">PriceCalculator</span> {
  <span class="cm-keyword">private</span> <span class="cm-type">double</span> <span class="cm-variable">primaryBasePrice</span>;
  <span class="cm-keyword">private</span> <span class="cm-type">double</span> <span class="cm-variable">secondaryBasePrice</span>;
  <span class="cm-keyword">private</span> <span class="cm-type">double</span> <span class="cm-variable">tertiaryBasePrice</span>;
  
  <span class="cm-keyword">public</span> <span class="cm-variable">PriceCalculator</span>(<span class="cm-variable">Order</span> <span class="cm-variable">order</span>) {
    <span class="cm-comment">// Copy relevant information from the</span>
    <span class="cm-comment">// order object.</span>
  }
  
  <span class="cm-keyword">public</span> <span class="cm-type">double</span> <span class="cm-variable">compute</span>() {
    <span class="cm-comment">// Perform long computation.</span>
  }
}</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/substitute-algorithm">Substitute Algorithm</a></td></tr>
<tr>
<td>So you want to replace an existing algorithm with a new one?<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;"><span class="cm-type">String</span> <span class="cm-def">foundPerson</span>(<span class="cm-type">String</span>[] <span class="cm-variable">people</span>){
  <span class="cm-keyword">for</span> (<span class="cm-type">int</span> <span class="cm-variable">i</span> <span class="cm-operator">=</span> <span class="cm-number">0</span>; <span class="cm-variable">i</span> <span class="cm-operator">&lt;</span> <span class="cm-variable">people</span>.<span class="cm-variable">length</span>; <span class="cm-variable">i</span><span class="cm-operator">++</span>) {
    <span class="cm-keyword">if</span> (<span class="cm-variable">people</span>[<span class="cm-variable">i</span>].<span class="cm-variable">equals</span>(<span class="cm-string">"Don"</span>)){
      <span class="cm-keyword">return</span> <span class="cm-string">"Don"</span>;
    }
    <span class="cm-keyword">if</span> (<span class="cm-variable">people</span>[<span class="cm-variable">i</span>].<span class="cm-variable">equals</span>(<span class="cm-string">"John"</span>)){
      <span class="cm-keyword">return</span> <span class="cm-string">"John"</span>;
    }
    <span class="cm-keyword">if</span> (<span class="cm-variable">people</span>[<span class="cm-variable">i</span>].<span class="cm-variable">equals</span>(<span class="cm-string">"Kent"</span>)){
      <span class="cm-keyword">return</span> <span class="cm-string">"Kent"</span>;
    }
  }
  <span class="cm-keyword">return</span> <span class="cm-string">""</span>;
}</pre></td>
<td>Replace the body of the method that implements the algorithm with a new algorithm.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;"><span class="cm-type">String</span> <span class="cm-def">foundPerson</span>(<span class="cm-type">String</span>[] <span class="cm-variable">people</span>){
  <span class="cm-variable">List</span> <span class="cm-variable">candidates</span> <span class="cm-operator">=</span>
    <span class="cm-variable">Arrays</span>.<span class="cm-variable">asList</span>(<span class="cm-keyword">new</span> <span class="cm-type">String</span>[] {<span class="cm-string">"Don"</span>, <span class="cm-string">"John"</span>, <span class="cm-string">"Kent"</span>});
  <span class="cm-keyword">for</span> (<span class="cm-type">int</span> <span class="cm-variable">i</span><span class="cm-operator">=</span><span class="cm-number">0</span>; <span class="cm-variable">i</span> <span class="cm-operator">&lt;</span> <span class="cm-variable">people</span>.<span class="cm-variable">length</span>; <span class="cm-variable">i</span><span class="cm-operator">++</span>) {
    <span class="cm-keyword">if</span> (<span class="cm-variable">candidates</span>.<span class="cm-variable">contains</span>(<span class="cm-variable">people</span>[<span class="cm-variable">i</span>])) {
      <span class="cm-keyword">return</span> <span class="cm-variable">people</span>[<span class="cm-variable">i</span>];
    }
  }
  <span class="cm-keyword">return</span> <span class="cm-string">""</span>;
}</pre></td>
</tr>

</table>

-----

> :+1: Moving Features between Objects

| **Diagrammatic** representation | **Theoretical** _refers to something based on theory or abstract reasoning._ |
| :-- | :-- |
| ![image](https://github.com/user-attachments/assets/9ecb3c6d-448e-4f90-9425-894cc8734855) | [**Moving Features between Objects**](https://refactoring.guru/refactoring/techniques/composing-methods) Even if you have distributed functionality among different classes in a less-than-perfect way, there’s still hope.<br/><br/>These refactoring techniques show how to safely move functionality between classes, create new classes, and hide implementation details from public access. |

<table>
  <tr>
    <th>Problem</th>
    <th>Solution</th>
  </tr>

<tr><td colspan="2"><a href="https://refactoring.guru/move-method">Move Method</a></td></tr>
<tr>
<td>A method in a class is used more in another class than in its own class, indicating that it would be better placed in the class where it is used more frequently.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: OrderService.java
public class OrderService {
    public double calculateDiscount(Order order) {
        // Some complex discount calculation logic
        return order.getTotal() * 0.1;
    }
}

// File: InvoiceService.java
public class InvoiceService {
    OrderService order = new OrderService();
    
    public void generateInvoice(Order order) {
// Uses the method from OrderService more 
// frequently than OrderService itself
        double discount 
           = order.calculateDiscount(order);
        // Additional invoice generation logic
    }
}
</pre></td>
<td>The method is moved to the class where it is used more. The original method is either removed or replaced with a call to the new method in the other class.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: OrderService.java
public class OrderService {
    // No longer has calculateDiscount(),
    // since it's moved to InvoiceService
}

// File: InvoiceService.java
public class InvoiceService {
    double calculateDiscount(Order order) {
        // Moved the discount calculation logic here
        return order.getTotal() * 0.1;
    }

    public void generateInvoice(Order order) {
// Now directly calls cD() in the same class
        double discount = calculateDiscount(order);
        // Additional invoice generation logic
    }
}
</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/move-field">Move Field</a></td></tr>
<tr>
<td>A field is used more in another class than in its own class.</td>
<td>Create a field in a new class and redirect all users of the old field to it.</td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/extract-class">Extract Class</a><br/><br/>This refactoring method will help maintain adherence to the Single Responsibility Principle. The code of your classes will be more obvious and understandable.</td></tr>
<tr>
<td>When one class does the work of two, awkwardness results.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
public class Invoice {
    private String customerName;
    private List<String> items;
    private List<Double> prices;

    public Invoice(String customerName) {
        this.customerName = customerName;
        items = new ArrayList<>();
        prices = new ArrayList<>();
    }

    public void addItem(String item, double price) {
        items.add(item);
        prices.add(price);
    }
    public double getTotalAmount() {
        return prices.stream().mapToDouble(Double::doubleValue).sum();
    }
    public void printInvoice() {
        //...
    }
}
</pre></td>
<td>Instead, create a new class and place the fields and methods responsible for the relevant functionality in it.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// InvoiceItems.java
public class InvoiceItems {
    private List<String> items = new ArrayList<>();
    private List<Double> prices = new ArrayList<>();

    public void addItem(String item, double price) {
        items.add(item);
        prices.add(price);
    }
    public double getTotalAmount() {
        return prices.stream().mapToDouble(Double::doubleValue).sum();
    }
}

// Invoice.java
public class Invoice {
    private String customerName;
    private InvoiceItems invoiceItems = new InvoiceItems();

    public void addItem(String item, double price) {
        invoiceItems.addItem(item, price);
    }
    public double getTotalAmount() {
        return invoiceItems.getTotalAmount();
    }
    public void printInvoice() {
        //...
    }
}
</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/inline-class">Inline Class</a><br/><br/><b>Simplifies the design</b>: The Address class was only used by Employee, so it doesn't need to exist on its own.<br/><b>Reduces complexity</b>: Fewer classes mean easier code maintenance and understanding</td></tr>
<tr>
<td>The Inline Class refactoring is used when a class is no longer useful on its own and can be merged into another class to simplify the design. The class is small, used in only one place, and does not add enough value to justify its existence.<br/><br/>In the example below, <code>Address</code> is a small class that is only used in the <code>Employee</code> class. Since it's not doing much, it might be a candidate for inlining.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: Address.java
public class Address {
    private String street;
    private String city;
}

// File: Employee.java
public class Employee {
    private String name;
    private Address address;

    public String getAddressDetails() {
        return address.getStreet() + ", " + address.getCity();
    }
}
</pre></td>
<td>You can eliminate the class by moving its functionality into the class that uses it.<br/><br/>We will <b>inline</b> the </code>Address</code> class into <code>Employee</code> by removing <code>Address</code> and directly adding its fields to <code>Employee</code>.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: Employee.java (after refactoring)
public class Employee {
    private String name;
    private String street;
    private String city;

    public Employee(String name, String street, String city) {
        this.name = name;
        this.street = street;
        this.city = city;
    }

    public String getAddressDetails() {
        return street + ", " + city;
    }
}
</pre></td>
</tr>


<tr><td colspan="2"><a href="https://refactoring.guru/hide-delegate">Hide Delegate</a><br/><p>Delegate in simple words means to assign or entrust a task or responsibility to someone else, usually someone who is more suited or specialized to handle it.<br/>For example, if you're in charge of a team project and ask a team member to take care of a specific task, you are delegating that task to them.</p></td></tr>
<tr>
<td>In some cases, a class delegates a lot of work to another class, and the client of the class is aware of this delegation. This can lead to unnecessary exposure of the delegation relationship to the client. The refactoring "Hide Delegate" aims to eliminate the need for the client to be aware of the intermediary delegate class.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: CustomerAddress.java
public class CustomerAddress {
    public String getAddress() {
        return "123 Main St";
    }
}

// File: Customer.java
public class Customer {
    private CustomerAddress address;

    public Customer(CustomerAddress address) {
        this.address = address;
    }

    public CustomerAddress getAddress() {
        return address;
    }
}

// File: Client.java
public class Client {
    public static void main(String[] args) {
        CustomerAddress customerAddress = new CustomerAddress();
        Customer customer = new Customer(customerAddress);

        // The client knows about CustomerAddress and directly accesses it
        String address = customer.getAddress().getAddress();
        System.out.println(address);  // Output: 123 Main St
    }
}
</pre></td>
<td>Instead of making the client call methods on the delegate class directly, you can hide the delegate behind a method in the delegating class. This allows the delegating class to maintain control over the interaction, making the delegate class less visible to the client.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: CustomerAddress.java
public class CustomerAddress {
    // No longer needs to be exposed
    public String getAddress() {
        return "123 Main St";
    }
}

// File: Customer.java
public class Customer {
    private CustomerAddress address;

    public Customer(CustomerAddress address) {
        this.address = address;
    }

    // Hiding the delegate method
    public String getAddress() {
        return address.getAddress();  // Delegate the call internally
    }
}

// File: Client.java
public class Client {
    public static void main(String[] args) {
        CustomerAddress customerAddress = new CustomerAddress();
        Customer customer = new Customer(customerAddress);

        // Now the client interacts directly with the Customer class, without knowing about CustomerAddress
        String address = customer.getAddress();  // Direct access to getAddress() method
        System.out.println(address);  // Output: 123 Main St
    }
}

</pre></td>
</tr>


<tr><td colspan="2"><a href="https://refactoring.guru/remove-middle-man"><b>Remove Middle Man</b></a>  <sup><a href="https://www.jetbrains.com/help/idea/remove-middleman.html">JetBrains</a></sup><p>Removing the "middle man" by simplifying the method calls and eliminating unnecessary indirection.</p><br/><p>The "Remove Middleman" refactoring simplifies the design by eliminating unnecessary intermediary method calls.<p></td></tr>
<tr>
<td>A class has too many methods that simply delegate to other objects.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">// Original call hierarchy:
applicationServiceImpl.validate() 
  -> applicationDaoImpl.recordExists()
     -> jdbcTemplateHelper.recordExists()
</pre></td>
<td>Delete these methods and force the client to call the end methods directly.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">// After refactoring:
applicationServiceImpl.validate()
      -> jdbcTemplateHelper.recordExists()</pre><p>By removing <code>ApplicationDaoImpl.recordExists()</code>, you're making the code more direct and reducing unnecessary layers of abstraction.</p></td>
</tr>


<tr><td colspan="2"><a href="https://refactoring.guru/introduce-foreign-method">Introduce Foreign Method</a><br/>The Introduce Foreign Method refactoring is used when you want to move a method from one class to another class where it is more relevant. This is helpful when a method in a class doesn't logically belong to it but is frequently used in another class.</td></tr>
<tr>
<td>You have a method that logically belongs to another class, but it is currently located in the wrong class.<br/><br/><b>Example Before Refactoring</b>: Let’s say we have a Customer class that checks if the customer is eligible for a discount. But logically, this method should belong in the DiscountCalculator class.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: Customer.java
public class Customer {
    private String name;
    private int age;
    private boolean isPremium;

    // The method should logically belong to DiscountCalculator, not Customer
    public boolean isEligibleForDiscount() {
        return age > 60 || isPremium;  // Discount rule
    }
}

// File: DiscountCalculator.java
public class DiscountCalculator {
    // This class should have the method to calculate discounts, but it's not there
}
</pre></td>
<td>Move the method to the correct class and change the calling code accordingly.<br/><br/><b>After Refactoring (Introduce Foreign Method)</b>: We will move the isEligibleForDiscount() method from Customer to DiscountCalculator class.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: DiscountCalculator.java (after refactoring)
public class DiscountCalculator {

  public boolean isEligibleForDiscount(Customer customer) {
    return customer.getAge() > 60 || customer.isPremium();
  // Discount rule
  }
}

// File: Customer.java (after refactoring)
public class Customer {
  private String name;
  private int age;
  private boolean isPremium;

}
</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/introduce-local-extension">Introduce Local Extension</a></td></tr>
<tr>
<td>
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">

</pre></td>
<td>
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">

</pre></td>
</tr>

</table>


</details>


------

#### Design Patterns
Design Patterns are typical solutions to commonly occurring problems in software design. They are blueprints that can be taken and customized to solve a particular design problem in your code.

 * Design Patterns in Java - https://github.com/RefactoringGuru/design-patterns-java
 * All code should meet the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)