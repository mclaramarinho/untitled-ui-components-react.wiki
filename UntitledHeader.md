Country icon component

## Props

| prop | type | description | default value |
|------|------|-------------|---------------|
| size | number / [UntitledHeaderFontSizes](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitledheaderfontsizes) / undefined | The text size. If not provided is inferred by header level. | - |
| level | [UntitledHeaderLevels ](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitledheaderlevels ) / undefined | The header level (h1, h2, h3...). If a size is provided, the level is inferred. | h3 |
| text | string / number / undefined | The text content | false |
| weight | [UntitledFontWeights](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitledfontweights) / undefined | The text font-weight | regular |
| color | [UntitledColorShades](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitledcolorshades) / [UntitledColors](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitledcolors) / string / undefined | The text color. If string, should be the HEX code. | brand |
| styles | CSSProperties / undefined | Custom styles. | - |

## Component usage
`<UntitledHeader text="Hello World." level="h1" size="SM" weight="bold" />`