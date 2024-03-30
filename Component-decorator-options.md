Component decorator has following options:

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
            <td><code>selector</code></td>
            <td><code>string</code></td>
            <td>Yes</td>
            <td><code>true</code></td>
            <td>define the html selector for the component</td>
        </tr>
        <tr>
            <td><code>root</code></td>
            <td><code>boolean</code></td>
            <td>No</td>
            <td><code>false</code></td>
            <td>set this to <code>true</code> if the component is root component of application</td>
        </tr>
        <tr>
            <td><code>styles</code></td>
            <td><code>string</code> or <code>import()</code></td>
            <td>No</td>
            <td><code>''</code></td>
            <td>
                define the styles for the component through a string or by dynamic import of stylesheet. allowed stylesheet extensions are <code>scss</code>, <code>css</code>, <code>less</code>. <div><strong>Example of dynamic import:</strong></div><ul><li>for webpack template: <code>styles: import('./base.scss')</code></li><li>for vite template: <code>styles: import('./base.scss?inline')</code></li></ul>
            </td>
        </tr>
        <tr>
            <td><code>deps</code></td>
            <td><code>Function[]</code></td>
            <td>No</td>
            <td><code>[]</code></td>
            <td>define the services as array</td>
        </tr>
        <tr>
            <td><code>standalone</code></td>
            <td><code>boolean</code></td>
            <td>No</td>
            <td><code>false</code></td>
            <td>if true then the component is not affected by global styles. to make this work, shadowDomEncapsulation should be true</td>
        </tr>
        <tr>
            <td><code>shadowDomEncapsulation</code></td>
            <td><code>boolean</code></td>
            <td>No</td>
            <td><code>true</code></td>
            <td>if true, component adopts browser's native shadowDom encapsulation else it resort to emulation. when set to false, ensure the styles are wrapped around <code>:host<code> selector. without this the component styles may not reflect properly</td>
        </tr>
    </tbody>
</table>