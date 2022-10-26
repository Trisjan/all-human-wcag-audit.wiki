## 📊 De test
![image](https://user-images.githubusercontent.com/74552944/197503063-235f2989-4008-4c80-84b9-fa119128bdec.png)

## 📝 Lighthouse rapport
### ✅ Goed
* [aria-*] attributes match their roles
* [aria-hidden="true"] is not present on the document body
* [role]s have all required [aria-*] attributes
* [role] values are valid
* [aria-*] attributes have valid values
* [aria-*] attributes are valid and not misspelled
* Image elements have [alt] attributes
* [user-capalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5
* [aria-hidden="true"] elements do not contain focusable descendents
* The page contains a heading, skip link, or landmark region
* Document has a <title> element
* frame or iframe elements have a title
* html element has a [lang] attribute
* html element has a valid value for its [lang] attribute
* Lists contain only elements and script supporting elements (<script> and <template>)
* List items are contained within unorderd list or ordered list parent elements
* Heading elements appear in a sequentially-descending order

Beschrijving in grote lijnen:
* The aria-label attribute defines a string value that labels an interactive element.
* Alt: All images must have alternate text to convey their purpose and meaning to screen reader users.
* Each page must have a main landmark to provide a mechanism to bypass repeated blocks of content or interface elements (like header and navigation) and quickly arrive at the main content.
* The HTML document must have a title element to provide users with an overview of its content, and when present, it must not be empty.
* 


### ❌ Slecht
Contrast "Background and foreground colors do not have a sufficient contrast ratio.":
Er zit geen goed contrast in waardoor sommige teksten niet altijd even goed leesbaar zijn.

![image](https://user-images.githubusercontent.com/74552944/197507057-5a87811e-579d-4d5c-82cc-67e61e2a565e.png)

Names and labels "Links do not have a discernible name":


![image](https://user-images.githubusercontent.com/74552944/197507252-4c56cc4c-2a81-4d58-bcc5-c697d7c35eae.png)
