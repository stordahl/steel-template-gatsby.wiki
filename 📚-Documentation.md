This documentation is a guide for concepts &amp; sticking points you may have while working with this starter. 

### 1. How to use the theming system

The theming system is based in CSS custom properties; there is a suite of properties declared by default on the root element of the DOM tree. These properties are set on elements through out the whole FE including the cart. To change the styling of this starter, simply change the values 

Currently the properties that make up the theme consist of the following...
| Property    | Description            | Default Value |
|-------------|------------------------|--------------:|
| black       | sets default black color | #1F1F1F |
| white       | sets default white color | #FFF |
| bg          | controls the background color | var(--white) |
| shadow      | controls shadow on the category filter &amp; in the cart | 0px 0px 15px #1f1f1f40 |
| fontColor   | defines color of all text & (by default) all borders | var(--black) |
| border      | controls border on all buttons &amp; inputs. | 3px solid var(--fontColor) |
| borderRadius | controls border radius on all buttons &amp; inputs. | 5px |
| headingFont, subheadingFont, bodyFont | controls font family (heading: h1-h3, subheading: h4-h6, body: p) | 'Mukta Mahee', sans-serif |
| headingColor, subheadingColor, bodyColor | controls font color (heading: h1-h3, subheading: h4-h6, body: p) | var(--fontColor) |
| headingSize, subheadingSize, bodySize | controls font size (heading: h1, subheading: h4, body: p) | heading: 2rem, subheading: 1.75rem, body: 1.2rem |
| linkColor | controls color of links | var(--fontColor) |
| linkDecoration | sets link decoration | underline |
| linkDecorationHover | sets link decoration on hover | none |
| linkFont | controls link font family | var(--bodyFont) |
| linkSize | controls link font size | var(--bodySize) |
| buttonFill | sets button fill color | var(--white) |
| buttonRadius | sets button border radius | var(--borderRadius) |
| buttonBorder | controls button border | var(--border) |
| buttonFont | controls button font family | var(--bodyFont) |
| buttonFontSize | controls button font size | var(--bodySize) |

      

