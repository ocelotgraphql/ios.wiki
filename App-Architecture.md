## Overall structure 🏛

The code-base is split into several frameworks (features or shared code), and one iOS-Application called *App*.

<table>
  <tr>
    <th>iOS Application</th>
    <td>App</td>
  </tr>
  <tr>
    <th>Shared</th>
    <td>Common, CommonUI, GraphQL (external)</td>
  </tr>
  <tr>
    <th>Features</th>
    <td>Playground, PlaygroundUI, PlaygroundBrowserUI</td>
  </tr>
</table>

> Every feature *module* lives inside the `Feature/` directory, where else the `App` and shared internal libraries are placed at the root level.

## External dependencies 📦

External dependencies will be integrated via [**Carthage**](https://github.com/Carthage/Carthage).

## MVVM-C 🤙

Ocelot will use a combination of `Model`s, `View`s, `ViewModel`s, and `Coordinators`.