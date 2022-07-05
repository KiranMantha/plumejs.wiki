Creating service is as simple as creating a component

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
  import { Component, IHooks, Renderer } from '@plumejs/core';

  @Component({
    selector: 'test-ele',
    deps: [PersonService, Renderer]
  })
  class TestEle implementing IHooks {
    test:string;
    data:Array<string> = [];

    constructor(private personSrvc:PersonService, private renderer: Renderer){
      this.text = 'hello world!'
    }

    mount(){
      this.personSrvc.getPersons().then(data => {
        this.data = data;
        this.renderer.update(); // triggers change detection and update view
      })
    }

    ...
  }
```

Services in PlumeJs are singleton

> :warning: Always make sure that the order of deps and constructor arguments is same. The system won't check for types at compile time which will cause defects at runtime.
