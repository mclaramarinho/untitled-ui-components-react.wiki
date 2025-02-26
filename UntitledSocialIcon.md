Integration icon component

## Props

| prop | type | description | default value |
|------|------|-------------|---------------|
| social | string | The social network name (checkout options lists below). | - |
| variant | "default" / "gray-default" / "gray-hover" / "white-default" / "white-hover" | The color pattern style. | default |
| size | [ImageSizeType](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#imagesizetype) / undefined | The icon size values for width and/or height | - |
| ariaHidden | boolean / undefined | Sets the aria-hidden attribute. | false |
| altText | string | Sets the aria-label attribute. | Icon <country-name> |


## Component usage
`<UntitledSocialIcon social="youtube" altText="Youtube icon" />`


### Country options:
| Social Network     |
|--------------------|
| angellist          |
| apple              |
| clubhouse          |
| discord            |
| dribble            |
| facebook           |
| figma              |
| github             |
| google             |
| instagram          |
| layers             |
| linkedin           |
| pinterest          |
| reddit             |
| signal             |
| snapchat           |
| telegram           |
| tiktok             |
| tumblr             |
| x_twitter          |
| youtube            |


## Set custom size
### Set with pre-configured icon sizes

`<UntitledIntegrationIcon social="youtube" altText="Youtube icon" size={FixedIconSize.XXL} />`

### Set with custom size
`const sizeObject: ImageSizeType = {
  width: 120,
  height: 120
};`

`<UntitledSocialIcon social="youtube" altText="Youtube icon" size={sizeObject} />`
