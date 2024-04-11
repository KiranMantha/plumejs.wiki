PlumeJS allows us to pass sanitised html string as shown below:

```typescript
@Component({...})
class TestComponent {
  render() {
    return html`
        <div ${{ 'html': <your-sanitised-static-html-string> }}></div>
    `
  }
}
```