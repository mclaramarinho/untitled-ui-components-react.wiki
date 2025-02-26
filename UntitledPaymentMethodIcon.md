Payment method icon component

## Props

| prop | type | description | default value |
|------|------|-------------|---------------|
| paymentMethod | string | The payment method name (See the options section below). | - |
| size | [ImageSizeType](https://github.com/mclaramarinho/untitled-ui-components-react/wiki/Type-Reference#imagesizetype) / undefined | The icon size values for width and/or height | - |

## Component usage
`<UntitledPaymentMethodIcon paymentMethod="Affirm" altText="Affirm icon" />`

### Country options:
| Payment Method      |
|---------------------|
| Affirm              |
| Alipay              |
| Amazon              |
| AMEX                |
| ApplePay            |
| Bancontact          |
| Bitcoin             |
| BitcoinCash         |
| Bitpay              |
| Citadele            |
| DinersClub          |
| Discover            |
| Elo                 |
| Etherium            |
| Forbrugsforeningen  |
| giropay             |
| GooglePay           |
| Ideal               |
| Interac             |
| JCB                 |
| Klarna              |
| Lightcoin           |
| Maestro             |
| Mastercard          |
| Payoneer            |
| PayPal              |
| Paysafe             |
| Qiwi                |
| SEPA                |
| ShopPay             |
| Skrill              |
| Sofort              |
| Stripe              |
| UnionPay            |
| Verifone            |
| Visa                |
| Webmoney            |
| WeChat              |
| Yandex              |



## Set custom size
### Set with pre-configured icon sizes

`<UntitledPaymentMethodIcon paymentMethod="Affirm" altText="Affirm icon" size={FixedIconSize.XXL} />`

### Set with custom size
`const sizeObject: ImageSizeType = {
  width: 120,
  height: 120
};`

`<UntitledPaymentMethodIcon paymentMethod="Affirm" altText="Affirm icon" size={sizeObject} />`
