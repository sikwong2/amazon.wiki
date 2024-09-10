# TextField
How to use:

1. import CustomTextField from '../components/CustomTextfield'
2. Use prop `label` to change aria-label, name, and iddro
3. Use prop `placeholder` to set the placeholder text. (NOTE: make sure to pass in SSR translations!)
4. Use prop `width` to set the width (NOTE: default is 100%, so it matches the width of the parent container, making it responsive)
5. Use prop `height` to set the height (NOTE: default is 2.5rem)
6. Use prop `multiline` to set to a textarea type input
7. Add any additional props as needed (InputProps or style)

Input props: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#attributes
Example usage:

```tsx
<CustomTextField
  label={t("login.password") || 'password'}
  placeholder={t("login.password")!}
  required
  type="password"
  name='Password' 
  sx={{mt: 1}}
  autoComplete="current-password"
  multiline={false}
/>
```

# Button
How to use:

1. Import CustomButton
2. Use prop `color` = primary (yellow), secondary (orange) or info (light blue) to change color
3. Use prop `variant` = contained for main buttons, text for secondary buttons, outlined for secondary info boxes
4. Use prop `pill` for rounded buttons
5. Use prop `label` ="name" adds the label to aria-label, name, and id
6. Default settings are variant=contained, color=primary

Example Usage (in order):
* `<CustomButton/>`
* `<CustomButton color=secondary pill/>`
* `<CustomButton variant=outlined/>`
* `<CustomButton variant=outlined color=info/>`
* `<CustomButton variant=text/>`

![image](https://github.com/sikwong2/amazon/assets/42552095/3471b8d7-1dfc-4772-b8d4-c382d3e918de)


# Language Button
How to use:
1. `import LanguageButton from './Language';`

Example Usage:
```tsx
<LanguageButton />
```
![image](https://github.com/user-attachments/assets/c5e3a048-0668-4d2f-b35d-db420222a760)



# Logo
Example Usage
```tsx
<Logo width={200} height={50} />
```

# Link
How to use:

* import CustomLink from '@/components/Link';
* Use prop `label` to change aria-label, name, and id
* Use prop `href` to specify the link to redirect to
* Use prop `variant` to specify link theme (colors). Default is `blue1`. Can select from [`blue1`, `blue2`, `gray`]

Example Usage:
- `<CustomLink href='/admin' label='test-link'>Test link</CustomLink> `
  ![image](https://github.com/sikwong2/amazon/assets/42552095/5493c288-37e5-459b-aa92-8031b932ce58)
- `<CustomLink href='/admin' label='test-link' variant='blue2'>Test link</CustomLink> `
  ![image](https://github.com/sikwong2/amazon/assets/42552095/2acd2c7e-b565-4552-9134-cfc66367eb17)
- `<CustomLink href='/admin' label='test-link' variant='gray'>Test link</CustomLink> `
  ![image](https://github.com/sikwong2/amazon/assets/42552095/06327ae2-bff2-41f8-ad12-fd3955fa1ee8)

NOTE about styling:
* To add styling using sx prop, wrap `<CustomLink>` around a MUI `<Box>` container and add desired styling to the box
* Have to do this because `<CustomLink>` props extends next/link's `LinkProps` rather than MUI's `LinkProps` so that we can use custom variants that don't clash with MUI's variants

Example Usage:
```tsx
<Box sx={{ fontSize:'13px' }}>
  <CustomLink label="vendor-account" href="/vendor" variant='blue2' >
    {t('vendor-account')}
  </CustomLink>
</Box>
```

# Card
How to use:

1. `import CustomCard from '@/components/Card';`
2. Use prop `type` to change rounded or pointy card type
3. Default settings is type = 'rounded'

Example Usage:
- `<CustomCard type='rounded'> `
  ![image](https://github.com/sikwong2/amazon/assets/42552095/ff37618a-5b18-4bf2-bf21-b97dabf03b85)

- `<CustomCard type='pointy'> `

  ![image](https://github.com/sikwong2/amazon/assets/42552095/477d0b67-7271-4f68-bc80-d4d72f2abe28)


# Divider
How to use:
1. `import CustomDivider from '@/components/Divider';`
2. Use text between tags to print words between dividers
3. Default settings with no text just shows a straight line

Example Usage:
- `<CustomDivider> {t("login.new-to-amazon")} </CustomDivider> `
  ![image](https://github.com/sikwong2/amazon/assets/42552095/42829971-67f1-4ec0-9a72-f92364c2fa64)
- `<CustomDivider></CustomDivider> `
  ![image](https://github.com/sikwong2/amazon/assets/42552095/06444883-abed-4b49-bb89-715df01008d1)

# Amazon Choice
How to use:
1. `import AmazonChoice from '@/components/AmazonChoice'`
2. Set any desired styling with `sx` prop

Example usage:
```tsx
<AmazonChoice sx={{mt:1}}/>
```
![image](https://github.com/sikwong2/amazon/assets/42552095/f133cd8b-b2df-4a70-951b-eb5cb0e883fd)

# Dropdown
How to use:
1. 'import CustomDropdown from '@/components/Dropdown'`
2. Use `label` prop to set aria-label and id
3. Use `values` props to pass in an array of selectable values for the drop down
  - Must be strings
4. Use `selectedValue` prop to set the default value
  - Should pass in a state variable
5. Use `setSelectedValue` prop to pass in state setter function to be set when values are clicked
6. Use `variant` prop to chhose variant (`label` variant is default)
  - `label` variant displays `{label: value}`
  - `noLabel` variant displays `{value}`

Example usage for `label` variant:
```tsx
      <CustomDropdown 
        label={t("product.quantity")} 
        selectedValue={quantity.toString()}  // default quantity, turn the number into a string
        setSelectedValue={handleSetValue}    // callback function that converts string back to number and calls `setValue` state setter
        sx={{ mr:3 }}
        values={Array.from({ length: Math.min(product.stock, 100)}, (_, i) => (i+1).toString())}  // set max of 100 values, converts numbers to strings
      />
```
![image](https://github.com/sikwong2/amazon/assets/42552095/1bc9524b-5f49-486a-bea7-fc46d75d5834)

![image](https://github.com/sikwong2/amazon/assets/42552095/7bc6534d-27be-403b-b710-a8479ce61173)

Example usage for `noLabel` variant:
```tsx
<CustomDropdown 
	label={'category'} 
	variant='noLabel'
	values={[]} 
	selectedValue={'All'} 
	setSelectedValue={undefined}
/>
```
![image](https://github.com/user-attachments/assets/3d7e9549-9e4a-49b1-a211-33b887a27b44)


# Price
How to use:
1. `import CustomPrice from '@/components/Price'`
2. Use `value` prop to pass in price (no need to convert)
3. Use optional `fontSize` prop to change dollar font size, which should be 2x the size of $ and cents (default: 2em)
4. Use optional `smallFontSize` prop to change $ and cents font size, which should be 1/2 the size of dollars (default: 1em)
5. Can add any additional props as needed (BoxProps)

Example usage:
```tsx
<CustomPrice value={product.price} sx={{ mb:2 }}/>
```
![image](https://github.com/sikwong2/amazon/assets/42552095/b313012e-3902-4193-b2d7-56a42f431bb1)


# Product Display
How to use:
1. `import ProductDisplay from '@/components/ProductDisplay'`
2. Use `images` prop to pass in a list of image urls to display

Example usage:
```tsx
<ProductDisplay images={product.image}/>
```
![image](https://github.com/sikwong2/amazon/assets/42552095/b5af50f6-cea2-4f71-96dd-64682d44bd92)

# Rating
How to use:
1. `import CustomRating from '@/components/Rating'`
2. Use `rating` prop to pass in rating (out of 5)
3. Can add any additional props as needed (RatingProps)

Example usage:
```tsx
<CustomRating rating={product.rating} size='small'/>
```
![image](https://github.com/sikwong2/amazon/assets/42552095/cb5547c3-437d-42fe-b01a-a824a76bb8f4)


# Random Delivery Date
How to use:
1. `import RandomDeliveryDate from '@/components/DeliveryDate'`
2. Use `offset` prop to return the date `offset` nunber of days from today

NOTE: This component simply returns the date in {day}, {month} {date} format. Any styling must be done manually

Example usage:
```tsx
      <Box aria-label='delivery-date' sx={{mt:1.6, mb:1.6}}>
        <CustomLink href='https://www.amazon.com/gp/help/customer/display.html?nodeId=GZXW7X6AKTHNUP6H' label='free-delivery'> {t("product.free-delivery")} </CustomLink>
        <Typography display='inline' sx={{ fontWeight:'bold', fontSize:'1rem' }}>
          <RandomDeliveryDate offset={7}/>     // Random Delivery Date component
        </Typography>
      </Box>
```

![image](https://github.com/sikwong2/amazon/assets/42552095/b5c56109-8c50-493b-aeb4-b511de15ac42)




# ImageCarousel
How to use:  
1. `import ImageCarousel from '@/components/Carousel'
2. Use `height` prop to adjust height of carousel, width is fullWidth so adjust with a box container
3. Pass in `images` prop as an array of image type to display images in carousel
    * image: string
    * id: string
    * description: string
    * title: string

Note: ImageCarousel uses the Carousel component from https://learus.github.io/react-material-ui-carousel/
* Can create other modified carousel components from this 

<img width="1120" alt="Screenshot 2024-05-28 at 2 14 57 PM" src="https://github.com/sikwong2/amazon/assets/122410161/c35aa8d9-dcd5-4ed3-896d-111489e7e259">


# Category Card
How to use:  
1. `import CategoryCard from `@/components/CategoryCard`
2. Pass in `title` prop as a string to display as the card header
3. Pass in `images` prop as an array of image type to display images in carousel
    * image: string
    * id: string
    * description: string
    * title: string

<img width="275" alt="Screenshot 2024-05-28 at 2 15 15 PM" src="https://github.com/sikwong2/amazon/assets/122410161/6fd14301-1a29-487a-9be2-f5fa64ba0814">

# Cart Item
How to use: 
1. `import CartItem from `@/components/CartItem`
2. Pass in `productId`, `product`, `quantity`

![image](https://github.com/sikwong2/amazon/assets/47063012/cea9fbd1-106d-4974-85d2-ab1656e83195)

# Footer
How to use: 
1. `import Footer from `@/components/Footer`
2. Use `</Footer>`

![image](https://github.com/sikwong2/amazon/assets/47063012/8c60a612-52d3-4a67-a855-41f66e174e31)

# Lock Button
How to use: 
1. `import LockButton from `@/components/LockButton`
2. Use `<LockButton></LockButton>`

![image](https://github.com/sikwong2/amazon/assets/47063012/3027aae1-3900-4790-9d93-d2dd5a0feb93)

# Radio Button
How to use: 
1. `import RadioButton from `@/components/RadioButton`
2. Pass in `label`, `value`, `checked`, `onChange`, `offset`
3. ![image](https://github.com/sikwong2/amazon/assets/47063012/023ff631-d67f-49be-83ae-7107d0862aab)

![image](https://github.com/sikwong2/amazon/assets/47063012/ef0c5e4b-396d-4b21-9518-155f681e6f90)

# Topbar
How to use: 
1. `import Topbar from `@/components/Topbar`
2. Use `</Topbar>`

![image](https://github.com/sikwong2/amazon/assets/47063012/63eaaff0-d141-41d2-856a-4d9e0559318f)

# Search Result Card
1. `import SearchResultCard from `@/components/SearchResultCard`
2. Pass in `images`, `title`
3. Use  ![image](https://github.com/sikwong2/amazon/assets/47063012/29b12151-7fda-4c65-accd-dd09548853f9)

![image](https://github.com/sikwong2/amazon/assets/47063012/cab557ce-7f5c-4c0f-a822-9b670da7f093)

# Checkout Item 
How to use: 
1. `import CheckoutItem from `@/components/CheckoutItem`
2. Pass in `productId`, `product`, `quantity`
3. Use ![image](https://github.com/sikwong2/amazon/assets/47063012/233d08ee-839c-4a22-9424-3545aa2b4070)

![image](https://github.com/sikwong2/amazon/assets/47063012/69af95b6-8618-4bb1-a868-16740350e42f)

# Order Card
How to use: 
1. `import OrderCard from `@/components/OrderCard`
2. Pass in `orderStatus`, `productIds`, `orderNumber`, `orderDate`
3. Use ![image](https://github.com/sikwong2/amazon/assets/47063012/bae8c96a-ec12-4636-9382-82113852482a)

![image](https://github.com/sikwong2/amazon/assets/47063012/736d725f-2c78-4e5b-be9b-160b8f064a86)

# Order Item
How to use: 
1. `import OrderItem from `@/components/OrderItem`
2. Pass in `productId`, `name`, `image`
3. Use ![image](https://github.com/sikwong2/amazon/assets/47063012/71d27fa1-7389-4a58-b9aa-836388afd624)

![image](https://github.com/sikwong2/amazon/assets/47063012/5ba5bd43-d9d5-47ab-a20b-f598e2bfe589)

# Tool Tip
How to use: 
1. `import CustomToolTip from `@/components/Tooltip`
2. Use ![image](https://github.com/sikwong2/amazon/assets/47063012/a6dc6c29-165e-4f1c-8ae9-62118491a907)

![image](https://github.com/sikwong2/amazon/assets/47063012/1ae8f011-88d7-4684-b030-1b299acbb118)


# RatingHistogramBar 
How to use:
1. `import CustomLinearProgress from '@/components/RatingHistogramBar'`
2. Use prop `value` to set value of the progress bar

# RatingHistogram
How to use:
1. `import CustomRatingHistogram from '@/components/RatingHistogram'`
2. Use prop `ratingHistogram` to pass in a RatingHistogram object

# ReviewDisplayItem
How to use:
1. `import ReviewListItem from '@/components/ReviewDisplayItem'`
2. Use prop `review` to pass in a Review object
3. Use prop `index` to pass in the index of the item

