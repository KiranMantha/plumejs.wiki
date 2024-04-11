PlumeJS allows bulk attribute mapping as shown in below example. Note that for bulk attributes, the format should be `${{ attrs: <your-attributes-object> }}`

``` typescript
@Component({...})
class TestComponent {

  generateAttributes() {
     return {
          attrs: {
              name: 'name',
              type: 'text',
              onchange: (e) => {
                  console.log(e.target.value)
              }
          }
     }
  }

  render() {
    return html`
        <input ${this.generateAttributes()}/>
    `
  }
}
```