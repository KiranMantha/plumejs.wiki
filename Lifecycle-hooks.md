`IHooks` interface provides `mount, unmount, onPropsChanged & ObservedProperties` lifecycle hooks.

## mount Hook

It is used to perform model data initialization as follows:

```typescript
import { Component, html, IHooks, Renderer } from '@plumejs/core';

@Component({
  selector: 'person-list',
  deps: [Renderer] // Renderer service is required to reflect changes in UI
})
class PersonsList implements IHooks {
  data: Array<string> = [];

  constructor(private renderer: Renderer) {}

  mount() {
    fetch('persons-api')
      .then((res) => res.json())
      .then((data) => {
        this.data = data;
        this.renderer.update(); // triggers change detection and update view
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

## umount Hook

It is used to execute any pendending subscriptions as follows:

```typescript
import { Component, html, IHooks } from '@plumejs/core';
import { from, Observable } from 'rxjs';

@Component({
  selector: 'person-list',
  deps: [Renderer]
})
class PersonsList implements IHooks {
  data: Array<string> = [];
  mySubscription: Observable;

  constructor(private renderer: Renderer) {}

  mount() {
    this.mySubscription = from(fetch('persons-api').then((res) => res.json()));

    this.mySubscription.subscribe((data) => {
      this.data = data;
      this.renderer.update(); // triggers change detection and update view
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

## onPropsChanged Hook with ObservedProperties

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
