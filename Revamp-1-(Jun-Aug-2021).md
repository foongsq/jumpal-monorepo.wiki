## Purpose of revamp
This revamp focuses on improving reusability of layouts and CSS components, and also improving user experience by updating UIUX designs.

## Design Decision: Use of Bootstrap

In the previous version of the application, no such theming libraries were used because we wanted the flexibility of creating everything from scratch. However, as we launched version 1 we found that most of the features we created did not need custom components and that components provided in libraries like Bootstrap would suffice. Hence to make the development process faster and focus on what’s important, we decided to use React Bootstrap.

## Design Decision: Use of CSS global variables

This time we decided to use CSS global variables for colors and common variables to make our CSS code easier to modify. This is to abstract out the lower level details from the css classes. For example, the CSS classes styling a red delete button only need to know the background of the button needs to be a chosen danger red color, but doesnt need to know which specific red color is chosen. Hence we use var(--dangerRed) in those classes styling the delete button and define the --dangerRed color in the root CSS file. 

**Pros:**
- Makes it easier for us to change the color of all the delete buttons at one go (if the chosen red color is changed)

**Cons:**
- Less flexibility for customizing colors in each component.

```
:root {
  --green50: #F1F8E9;
  --green100: #DCEDC8;
  --green200: #C5E1A5;
  --green300: #AED581;
  --green400: #9CCC65;
  --green500: #8BC34A;
  --green600: #7CB342;
  --green700: #689F38;
  --green800: #558B2F;
  --green900: #33691E;
  --greenA100: #CCFF90;
  --greenA200: #B2FF59;
  --greenA400: #76FF03;
  --greenA700: #64DD17;
  --bootstrapGreen: #28a745;
  --red: #C62828;
  --shadow: #888888;
  --borderRadius: 5px;
  --blueInputFocus: rgba(0, 127, 255, 0.25);
  --inputBorderColor: rgba(0, 0, 0, 0.15);
  --reactSelectOptionColor: #383838;
}
```

## Design Decision: Enforce commenting of CSS classes

Write comments like these that state what the CSS class is doing. This is to help us be more intentional with applying CSS styles. Often times when applying CSS it is easy to forget what a class is doing or accidentally keep redundant classes in the code. Sometimes we even spend extra time figuring out what a class is for and the rationale behind it before proceeding with actual changes. Hence writing these comments can help us keep track of the purpose of a class and facilitate the styling process.

```
/* For rounding bottom 2 corners of table
   For shadow effect
   For removing external borders of table */
.personalBestTable {
  border-radius: var(--borderRadius);
  box-shadow: 5px 5px 10px var(--shadow);
  border-top-style: hidden !important;
  border-bottom-style: hidden !important;
  border-left-style: hidden !important;
  border-right-style: hidden !important;
}
```

## Design Decision: Abstracting out common CSS code

I abstracted out common CSS code such as table styling, form styling. This is to reduce code duplication, and make it easier to make the styling on our application consistent.

## Reflections after revamp
Areas for improvement
- Loading of data (some asynchronous issues)
- Bug with react bootstrap