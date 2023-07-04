Creating component is a non-hectic task.

1. import `Component, html` functions and create component as follows

```typescript
import { Component, html } from '@plumejs/core';
import testEleStyles from './test-ele.scss';

@Component({
  selector: 'test-ele',
  styles: testEleStyles,
  root: true
})
class TestEle {
  test: string;

  constructor() {
    this.text = 'hello world!';
  }

  render() {
    return html`<div data-testid="container">${this.text}</div>`;
  }
}
```

>:warning: Through out the entire application there will be only one root component. Adding more than one root component will not render the page and throw duplicate root component error.

For styling one can use css or scss formats. but scss is the most preferred one. By default all plumejs components are render as block elements. They internally have `:host { display: block; }` property.
