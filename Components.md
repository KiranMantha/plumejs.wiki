## Basic component
Creating component is a non-hectic task.

1. import `Component, html` functions and create component as follows

```typescript
import { Component, html } from '@plumejs/core';
import testEleStyles from './test-ele.scss';

@Component({
  selector: 'test-ele',
  styleUrl: testEleStyles,
  root: true
})
class TestEle {
  test: string;

  constructor() {
    this.text = 'hello world!';
  }

  render() {
    return html`<div>${this.text}</div>`;
  }
}
```

Note: Through out the entire application there will be only one root component. Adding more than one root component will not render the page and throw duplicate root component error.

For styling one can use css or scss formats. but scss is the most preferred one. By default all plumejs components are render as block elements. They internally have `:host { display: block; }` property.


## Lifecycle Hooks

`IHooks` interface provides `mount, unmount, onPropsChanged & ObservedProperties` lifecycle hooks.

### mount Hook

It is used to perform model data initialization as follows:

```typescript
import { Component, html, IHooks } from '@plumejs/core';

@Component({
  selector: 'person-list'
})
class PersonsList implements IHooks {
  data: Array<string> = [];

  constructor() {}

  mount() {
    fetch('persons-api')
      .then((res) => res.json())
      .then((data) => {
        this.data = data;
        this.update(); // triggers change detection and update view
      });
  }

  alertName(name: string) {
    alert(name);
  }

  render() {
    return html`<div>
      <ul>
        ${this.data.map(
          (item: string) =>
            html`<li
              onclick=${() => {
                this.alertname(item);
              }}
            >
              ${item}
            </li>`
        )}
      </ul>
    </div>`;
  }
}
```

### umount Hook

It is used to execute any pendending subscriptions as follows:

```typescript
import { Component, html, IHooks } from '@plumejs/core';
import { from, Observable } from 'rxjs';

@Component({
  selector: 'person-list'
})
class PersonsList implements IHooks {
  data: Array<string> = [];
  mySubscription: Observable;

  constructor() {}

  mount() {
    this.mySubscription = from(fetch('persons-api').then((res) => res.json()));

    this.mySubscription.subscribe((data) => {
      this.data = data;
      this.update(); // triggers change detection and update view
    });
  }

  unmount() {
    this.mySubscription.unsubscribe();
  }

  alertName(name: string) {
    alert(name);
  }

  render() {
    return html`<div>
      <ul>
        ${this.data.map(
          (item: string) =>
            html`<li
              onclick=${() => {
                this.alertname(item);
              }}
            >
              ${item}
            </li>`
        )}
      </ul>
    </div>`;
  }
}
```

### onPropsChanged Hook with ObservedProperties

It is called when ever the parent component called `setProps` on child component.

```typescript
import { Component, html, ComponentRef, IHooks } from '@plumejs/core';

@Component({
  selector: 'app-root'
})
class App {
  persons: IPersonsData;
  personsListRef: ComponentRef<PersonsList>;

  updatePersons() {
    // directly updating persons array will not update UI. so creating new array.
    this.persons = [...this.persons, new person record];
    this.personsListRef.setProps({ personsData: this.persons });
  }

  render() {
    return html`
      <button onclick=${() => { this.updatePersons(); }}>Update persons</button>
      <person-list ref=${(node) => { this.personsListRef = node; }}></person-list>
    `;
  }
}

@Component({
  selector: 'person-list'
})
class PersonsList implements IHooks {
  readonly ObservedProperties = <const>['personsData'];

  personsData: IPersonsData;

  onPropsChanged(oldValue: IPersonsData, newValue: IPersonsData) {
    // do your operation here.
    // no need to call `this.renderer.update()` here. It may cause undesired results.
    // dont have any return value.
  }

  render(){
    ...
  }
}
```

## Data Sharing

A prent component can pass data to children in two ways:

1. Read the rendered component as `ComponentRef` and call setprops. this is more helpful if component props depends on api.
2. Use `onbindprops` event on component. this is more helpful incase of loops.

### 1. Passing data using ComponentRef

```typescript
  import { Component, html, ComponentRef, Renderer, IHooks } from '@plumejs/core';

  @Component({
    selector: 'person-list',
    deps: [Renderer]
  })
  class PersonsList implements IHooks {
    data:Array<string> = [];
    persondetails:{ name: string; } = { name: '' };
    personDetailsRef: ComponentRef<PersonDetails>;

    constructor(private renderer: Renderer){}

    mount(){
      fetch('persons-api').then(res => res.json()).then(data => {
        this.data = data;
        this.renderer.update(); // triggers change detection and update view
      })
    }

    alertName(name:string){
      this.persondetails.name = name;
      this.personDetailsRef.setProps({ userdetails: this.persondetails }); // update the child component
    }

    render(){
      return html`<div>
        <ul>${
          this.data.map((item:string) => html`<li onclick=${()=>{ this.alertname(item); }}>${item}</li>`)
        }</ul>
        <person-details ref=${(node) => { this.personDetailsRef = node; }}></person-details>
      </div>`
    }
  }

  @Component({
    selector: 'person-details'
  })
  export class PersonDetails implements IHooks {
    readonly ObservedProperties = <const>['userDetails'];
    userDetails: { name: string; };

    onPropsChanged(oldValue: any, newValue: any) {
      console.log('oldvalue: ', oldValue);
      console.log('newvalue: ', newValue);
    }

    render(){
      if (this.userDetails && this.userDetails.name) {
        return html`${
          <div>${this.userdetails.name}</div>
        }`
      } else {
        return html`<div></div>`
      }
    }
  }

```

### 2. Passing data using onbindprops

```typescript
import { Component, html, ComponentRef, Renderer, IHooks, InputProps } from '@plumejs/core';

  @Component({
    selector: 'person-list',
    deps: [Renderer]
  })
  class PersonsList implements IHooks {
    data:Array<string> = [];
    persondetails:{ name: string; } = { name: '' };
    personDetailsRef: ComponentRef<PersonDetails>;

    constructor(private renderer: Renderer){}

    mount(){
      fetch('persons-api').then(res => res.json()).then(data => {
        this.data = data;
        this.renderer.update(); // triggers change detection and update view
      })
    }

    alertName(name:string){
      this.persondetails.name = name;
      this.personDetailsRef.setProps({ userdetails: this.persondetails }); // update the child component
    }

    render(){
      return html`<div>
        <ul>${
          this.data.map((item) => {
            return html`
              <person-list-item onbindprops=${(): InputProps<PersonListItem> => ({ person: item })} 
                onpersonclick=${(e) => {
                  this.alertname(e.detail.person);
                }}
              >
              </person-list-item>
            `
          })
        }</ul>
        <person-details ref=${(node) => { this.personDetailsRef = node; }}></person-details>
      </div>`
    }
  }

  @Component({
    selector: 'person-list-item',
    styles: `
      :host {
        display: list-item;
      }
    `,
    deps: [Renderer]
  })
  class PersonListItem implements IHooks {
    readonly ObservedProperties = <const>['person'];
    person: string;

    constructor(renderer: Renderer) {}

    render() {
      return html`
        <div onclick=${() => {
          this.renderer.emitEvent('personclick', {name: person})
        }}>${this.person}</div>
      `
    }
  }

  @Component({
    selector: 'person-details'
  })
  export class PersonDetails implements IHooks {
    readonly ObservedProperties = <const>['userDetails'];
    userDetails: { name: string; };

    onPropsChanged(oldValue: any, newValue: any) {
      console.log('oldvalue: ', oldValue);
      console.log('newvalue: ', newValue);
    }

    render(){
      if (this.userDetails && this.userDetails.name) {
        return html`${
          <div>${this.userdetails.name}</div>
        }`
      } else {
        return html`<div></div>`
      }
    }
  }
```

`UseRef` is deprecated. instead follow:

```typescript
import { Component } from '@plumejs/core';

@Component({
  selector: 'sample-comp'
})
class SampleComp {
  inputField: Ref<HTMLElement> = useRef(null); // deprecated
  inputField: HTMLElement;

  getRef() {
    console.log(this.inputField);
  }

  render() {
    return html`
      <div>
        <input type="text" ref=${this.inputField} /> // don't use this way
        <input
          type="text"
          ref=${(node) => {
            this.inputField = node;
          }}
        />
        // use ref like this
        <button
          onclick=${() => {
            this.getRef();
          }}
        >
          click
        </button>
      </div>
    `;
  }
}
```

