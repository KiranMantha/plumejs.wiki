`IHooks` interface provides `mount, unmount, onPropsChanged & ObservedProperties` lifecycle hooks.

## mount Hook

It is used to perform model data initialization as follows:

```typescript
import { Component, html, signal, IHooks } from '@plumejs/core';

@Component({
  selector: 'person-list'
})
class PersonsList implements IHooks {
  data = signal<Array<string>>([]);

  mount() {
    fetch('persons-api')
      .then((res) => res.json())
      .then((data) => {
        this.data.set(data);
      });
  }

  alertName(name: string) {
    alert(name);
  }

  render() {
    return html`<div>
      <ul>
        ${this.data().map(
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
import { Component, html, signal, IHooks } from '@plumejs/core';
import { from, Observable } from 'rxjs';

@Component({
  selector: 'person-list'
})
class PersonsList implements IHooks {
  data = signal<Array<string>>([]);
  mySubscription: Observable;

  mount() {
    this.mySubscription = from(fetch('persons-api').then((res) => res.json()));

    this.mySubscription.subscribe((data) => {
      this.data.set(data);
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
        ${this.data().map(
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
import { Component, html, ComponentRef, IHooks, Input } from '@plumejs/core';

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

  @Input() 
  personsData = signal<IPersonsData>([]);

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
