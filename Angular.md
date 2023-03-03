```
By default, angular builds and serves the application using JIT compiler:

ng build
ng serve

```

> What are Single Page Applications (SPA)?

Single page applications are web based applications that only need to be loaded once, with new functionality consisting of only minor changes to the user interface. It does not load new HTML pages to display the content of the new page, but rather generates it dynamically. This is made feasible by JavaScript's ability to alter DOM components on the current page. A Single Page Application method is speedier, resulting in a more consistent user experience.

<details>
  <summary>What are directives in Angular?</summary>

---

There are three kinds of directives in Angular:

 * Component directives with a template.
 * [Structural directives](https://angular.io/guide/structural-directives)—change the DOM layout by adding and removing DOM elements.
 * [Attribute directives](https://angular.io/guide/attribute-directives)—change the appearance or behavior of an element, component, or another directive.

Essentially, there are three types of directives in Angular 2 as shown in the  [figure below](https://www.c-sharpcorner.com/article/explore-directives-in-angular2/).
![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/explore-directives-in-angular2/Images/Clipboard02.jpg)

![image](https://user-images.githubusercontent.com/17373064/222395870-7563855f-62e1-47d3-af6d-4e2d5cb4ea97.png)


---

</details>

<details>
  <summary>What is data binding in Angular?</summary>

---

Data binding is one of the most significant and effective elements for creating communication between the DOM and the component. It makes designing interactive apps easier by reducing the need to worry about data pushing and pulling between the component and the template.

There are Four types of Data binding in Angular: 

Property Binding
Event Binding
String Interpolation
Two way data binding
Property Binding: One method of data binding is called property binding. In property binding, we connect a DOM element's property to a field that is a declared property in our TypeScript component code. In reality, Angular transforms string interpolation into property binding internally.

Event Binding: Using event binding, you may respond to DOM events like button clicks and mouse movements. When a DOM event (such as a click, change, or keyup) occurs, the component's designated method is called.

String Interpolation: In order to export data from TypeScript code to an HTML template( view ), String Interpolation is a one way data binding approach. The data from the component is shown to the view using the template expression enclosed in double curly braces. The value of a component property is added by using string interpolation.


---

</details>

<details>
  <summary>What is two way data binding in Angular?</summary>

---


Data sharing between a component class and its template is referred to as two-way data binding. If you alter data in one area, it will immediately reflate at the other end. This happens instantly and automatically, ensuring that the HTML template and TypeScript code are always up to date. Property binding and event binding are coupled in two-way data binding.


Example: 

app.component.ts
```ts
import { Component } from "@angular/core";
 
@Component({
  selector: "app",
  templateUrl: "./app.component.html",
})
export class AppComponent {
  data = "This is an example component of two way data binding.";
}
```
app.component.html
```html
<input [(ngModel)]="data"  type="text">
  <br> <br>
  <h2> You entered the data:  {{data}}</h2>
```
app.module.ts
```ts
import { NgModule } from "@angular/core";
import { BrowserModule } from "@angular/platform-browser";
import { FormsModule } from "@angular/forms";
 
import { AppComponent } from "./app.component";
 
@NgModule({
  imports: [BrowserModule, FormsModule],
  declarations: [AppComponent],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

---

</details>

> Explain string interpolation and property binding in Angular.
```
String interpolation and property binding are parts of data-binding in Angular.
Data-binding is a feature in angular, which provides a way to communicate between the component(Model) and its view(HTML template).
Data-binding can be done in two ways, one-way binding and two-way binding.
In Angular, data from the component can be inserted inside the HTML template. In one-way binding, any changes in the component will directly reflect inside the HTML template but, vice-versa is not possible. Whereas, it is possible in two-way binding.
String interpolation and property binding allow only one-way data binding.
String interpolation uses the double curly braces {{ }} to display data from the component. Angular automatically runs the expression written inside the curly braces, for example, {{ 2 + 2 }} will be evaluated by Angular and the output 4, will be displayed inside the HTML template. Using property binding, we can bind the DOM properties of an HTML element to a component's property. Property binding uses the square brackets [ ] syntax
```