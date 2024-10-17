In latest version, PlumeJS came up with robust `signal` mechanism. Cool part is this new implementation is completely independent of core framework. Means, one can copy the `augmentor` logic and use to build their own reactive engine.

With the introduction of `signal`, it became very easy to build extensions. Perfect example is [@plumejs/forms](https://github.com/KiranMantha/plumejs-forms). 

This is the main reason that PlumeJS completely removed hooks. 

## Using signal in component

Signals should be instantiate either when declaring a class level variable or in `constructor` of component and require an initial value. 

### Creating Signal at time of variable declaration
```typescript
import { Component, signal, html } from '@plumejs/core';

@Component({
  selector: 'app-sample-component'
})
export class SampleComponent {
  message = signal('');

  render() {
    return html`<div>
      ${this.message()}
      <button onclick=${() => { this.message.set('hello world') }}>click to greet me</button>
    </div>`
  }
}
```

### Creating Signal in constructor
```typescript
import { Component, signal, Signal, html } from '@plumejs/core';

@Component()
export class SampleComponent {
  message: Signal<string>;

  constructor() {
    this.message = signal('');
  }

  render() {
    return html`<div>
      ${this.message()}
      <button onclick=${() => { this.message.set('hello world') }}>click to greet me</button>
    </div>`
  }
}
```

The type of message will automatically inherited from signal return type. 

### Passing reducer as signal's 2nd argument

Say if you want to do some calculations based on previous signal state and new signal state, then we can pass a reducer (callback) as signal's 2nd argument

```typescript
import { Component, signal, Signal, html } from '@plumejs/core';

@Component()
export class SampleComponent {
  state = signal({message: '', isMessageUpdated: false }, (prevMessage, newMessage) => {
    const updatedMessage = {...prevState, ...newState};
    if(prevState.message !== newState.message) {
      updatedMessage.isMessageUpdated = true;
    }
    return updatedMessage;
  });

  render() {
    return html`<div>
      ${this.state().message}, ${this.state().isMessageUpdated}
      <button onclick=${() => { this.state.set({message: 'hello world'}) }}>click to greet me</button>
    </div>`
  }
}
```

Best part is, if there are multiple signals and all the signals are set at 1 time, the updates are batched. means there will be only 1 re-rendering.

Signals can only be used in components or library that is used in a component. They cannot be used in services.

 