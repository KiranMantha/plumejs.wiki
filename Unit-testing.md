The testing setup will be moved to [to-be published scoped package](https://github.com/KiranMantha/plumejs-testing) in future making everything independent for quick bug addressals.

Example testing repos: [plumejs-vite-testing](https://github.com/KiranMantha/plumejs-vite-testing), [plumejs-webpack-testing](https://github.com/KiranMantha/plumejs-webpack-testing)

## Testing Component
```typescript
import { TestBed, Fixture } from '@plumejs/core';
import { AppComponent } from 'src';

describe('Plumejs Component', () => {
  let appRoot: Fixture<AppComponent>;
  let model: AppComponent;

  beforeAll(async () => {
    appRoot = await TestBed.MockComponent(AppComponent);
    model = appRoot.componentInstance;
  });

  it('should render h1 element', () => {
    const h1: any = appRoot.element.querySelector('h1');
    expect(h1.innerHTML).toBe('Hello World');
  });

  it('should return "hello" on button click', () => {
    let span = appRoot.element.querySelector('span');
    expect(span.innerHTML).not.toContain('hello');
    model.greet();
    expect(span.innerHTML).toContain('hello');
  });

  afterAll(() => {
    TestBed.RemoveComponent(appRoot);
  });
});
```

## Testing Service
```typescript
class SampleService {
  data: any = {};

  callApi() {
    return fetch('https://jsonplaceholder.typicode.com/users')
      .then((res: any) => res.json())
      .then((res: any) => {
        this.data = res;
      });
  }
}

describe('Plumejs Service', () => {
  let servc: SampleService;
  let _fetch: any = fetch;

  beforeAll(() => {
    servc = new SampleService();
  });

  beforeEach(() => {
    _fetch.resetMocks();
  });

  it('should work', async () => {
    _fetch.mockResponseOnce(
      JSON.stringify({
        animals: ['cow', 'goat', 'lion']
      })
    );
    await servc.callApi();
    expect(servc.data.animals.length).toBe(3);
  });
});
```
