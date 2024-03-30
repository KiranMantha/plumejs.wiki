A parent component can pass data to children in two ways:

1. Read the rendered component as `ComponentRef` and call setprops. this is more helpful if component props depends on api.
2. Use `onbindprops` event on component. this is more helpful incase of loops.

## 1. Passing data using ComponentRef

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
    readonly observedProperties = <const>['userDetails'];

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

## 2. Passing data using data-input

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
              <person-list-item data-input=${{ person: item }} 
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
    readonly observedProperties = <const>['userDetails'];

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

> NOTE: `onbindprops` is not supported. instead use `data-input` attribute to pass props to child component
