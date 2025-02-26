Header component

## Props

| prop | type | description | default value |
|------|------|-------------|---------------|
| size | number / [UntitledTextFontSizes](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitledtextfontsizes) / undefined | The text size. If not provided is inferred by header level. | - |
| text | string / number / undefined | The text content | false |
| weight | [UntitledFontWeights](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitledfontweights) / undefined | The text font-weight | regular |
| color | [UntitledColorShades](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitledcolorshades) / [UntitledColors](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#untitledcolors) / string / undefined | The text color. If string, should be the HEX code. | brand |
| styles | CSSProperties / undefined | Custom styles. | - |

## Component usage
`<UntitledText text="Hello World." size="SM" weight="bold" />`