Creating service is as simple as creating a component. they can be defined by using `@Injectable` decorator.

### Injectable decorator options:

<table>
    <thead>
        <tr>
            <th>Option</th>
            <th>Type</th>
            <th>Required</th>
            <th>Defaults</th>
            <th>Usage</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>deps</code></td>
            <td><code>Function[]</code></td>
            <td>No</td>
            <td><code>[]</code></td>
            <td>define other services as array</td>
        </tr>
    </tbody>
</table>

### Example

```typescript
  import { Injectable } from '@plumejs/core';

  @Injectable()
  export class SampleService {
    getData() {
      return fetch('persons-api').then(res => res.json());
    }
  }

  @Injectable({ deps: [SampleService] })
  export class PersonService {
    constructor(private sampleService: SampleService) {}
    getPersons() {
      return this.sampleService.getData();
    }
  }

  // in component
  import { Component, IHooks, signal } from '@plumejs/core';

  @Component({
    selector: 'test-ele',
    deps: [PersonService, Renderer]
  })
  class TestEle implementing IHooks {
    test:string;
    data = signal<Array<string>>([]);

    constructor(private personSrvc:PersonService, private renderer: Renderer){
      this.text = 'hello world!'
    }

    mount(){
      this.personSrvc.getPersons().then(data => {
        this.data.set(data);
        this.renderer.update(); // triggers change detection and update view
      })
    }

    ...
  }
```

Services in PlumeJs are singleton

> [!WARNING] 
> Always make sure that the order of deps and constructor arguments is same. The system won't check for types at compile time which will cause defects at runtime.
