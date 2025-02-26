Icon component.

> Disclaimer: this component uses [React Feather](https://www.npmjs.com/package/react-feather) package to get the icon images.

## Props

| prop | type | description | default value |
|------|------|-------------|---------------|
| icon | string | The icon name (checkout [feather icons](https://feathericons.com/) for reference) | - |
| size | number / undefined | The icon size value for width and/or height | - |
| variant | "no-bg" / "light" / "double-color-light" / "double-color-dark" / "square-fill-light" / "square-fill" / "square-fill-dark" / "square-outline" | Icon style variant. | no-bg |
| bgColor | [UntitledColors](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitledcolors) / undefined | Sets the background color for the icon. | - |
| customBgColor | string / undefined | Sets the background color with a hex code. It sets the background(s)' colors automatically. | - |
| customSecondaryBgColor | string / undefined | Sets the background color (for double-color icons) with a hex code. | - |
| customIconColor | string / undefined | Sets the icon svg color by hex code. | - |
| iconColor | [UntitledColors](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitledcolors) / undefined | Sets the icon svg color by pre-existing color name. | - |
| styles | [UntitledIconStyles](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitlediconstyles) / undefined | Sets the icon svg color by pre-existing color name. | - |

## Component usage
`<UntitledIcon icon="camera" />`
