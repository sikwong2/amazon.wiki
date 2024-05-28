# TextField
How to use:

* import CustomTextField from '../components/CustomTextfield'
* Use prop `label` to change aria-label, name, and id
* Use prop `placeholder` to set the placeholder text. (NOTE: make sure to pass in SSR translations!)
* Use prop `width` to set the width (NOTE: default is 100%, so it matches the width of the parent container, making it responsive)
* Use prop `height` to set the height (NOTE: default is 2.5rem)
* Add any additional props as needed (InputProps or style)

Input props: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#attributes  
Example usage:

`<CustomTextField
  label={t("login.password") || 'password'}
  placeholder={t("login.password")!}
  required
  type="password"
  name='Password' 
  sx={{mt: 1}}
  autoComplete="current-password"
/>`



# Button
How to use:

* Import CustomButton
* Use prop `color` = primary (yellow), secondary (orange) or info (light blue) to change color
* Use prop `variant` = contained for main buttons, text for secondary buttons, outlined for secondary info boxes
* Use prop `pill` for rounded buttons
* Use prop `label` ="name" adds the label to aria-label, name, and id
* Default settings are variant=contained, color=primary


In order:
* `<CustomButton/>`
* `<CustomButton color=secondary pill/>`
* `<CustomButton variant=outlined/>`
* `<CustomButton variant=outlined color=info/>`
* `<CustomButton variant=text/>`
![image](https://github.com/sikwong2/amazon/assets/122410161/a83a3e94-3b3c-400f-8cd6-10a1bc3c3b9e)

# Language Button

# Logo

`<Logo width={200} height={50} />`




# Link
How to use:

* import CustomLink from '@/components/Link';
* Use prop `label` to change aria-label, name, and id
* Use prop `href` to specify the link to redirect to
* Use prop `variant` to specify link theme (colors). Default is blue1. Can select from [blue1, blue2, gray]

Example Usage:


`<CustomLink href='/admin' label='test-link'>Test link</CustomLink> `


`<CustomLink href='/admin' label='test-link' variant='blue2'>Test link</CustomLink> `


`<CustomLink href='/admin' label='test-link' variant='gray'>Test link</CustomLink> `


NOTE about styling:

* To add styling using sx prop, wrap <CustomLink> around a MUI <Box> container and add desired styling to the box
* Have to do this because CustomLink props extends next/link's LinkProps rather than MUI's LinkProps so that we can use custom variants to don't clash with MUI's variants

Example Usage:

`<Box sx={{ fontSize:'13px' }}>
  <CustomLink label="vendor-account" href="/vendor" variant='blue2' >
    {t('vendor-account')}
  </CustomLink>
</Box>`



# Card
How to use:

* `import CustomCard from '@/components/Card';`
* Use prop `type` to change rounded or pointy card type
* Default settings is type = 'rounded'

Example Usage:


`<CustomCard type='rounded'> `


`<CustomCard type='pointy'> `



# Divider
How to use:

* `import CustomDivider from '@/components/Divider';`
* Use text between tags to print words between dividers
* Default settings with no text just shows a straight line

Example Usage:


`<CustomDivider> {t("login.new-to-amazon")} </CustomDivider> `


`<CustomDivider></CustomDivider> `