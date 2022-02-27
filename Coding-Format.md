Here is the coding format we'll be using

# Code Formatting Rules

This code formatting rules documentation includes the basic styling, naming, and commenting rules that should be universally applied throughout the development and maintenance phase of this project.

## General

- Consistent code indentation should be preserved. Since we're working on
a web project (which typically consists of multiple hierarchies), 4-tab 
indentations are preferred for CSS and javascript and 2 for HTML. For example:

	```CSS
	* {
		padding: 0;
		margin: 0;
	}
	```

	```javascript
	function buttonEventHandler() {
		...
	}
	```
## Commenting
- All main sections of HTML should be commented well. Refrain from over commenting on each and every sub-component.
 
	```html
	<!-- What the header section might contain -->
	<div id="header">
		...
	</div>
	```
- CSS styles that style a specific section should be grouped together and commented on.
- Apart from parts where the particular solution might be confusing, each new object and function used while writing javascript should be commented on.

	```javascript
	// describes the basic I/O and general use-case of the function
	function doSomething() {
		...
	}
	```

## ID and Classes
- ID and Class names for elements should come before all attributes 
- ID should come before class names. For example:

    `<p id="introParagraph" class="hoverRed">`

## Variable Namings

- We would be using pascalCase variable naming style. For example:

    `class="redButton", class="rightSection"`

## CSS 
- Inline or header styling risks inefficiency and confusion, external styling should be used throughout the project.
- Whenever using colors use CSS root variables. For all colors and things that could be fixed like paddings or margins or border width. For example:

    ```css
    :root {
        --main-bg-color: brown;
    }
    element {
        background-color: var(--main-bg-color);
    }
    ```

## JavaScript  
- Opening delimiters should be on the same line as the function of the statement name. 
For example:

    ```javascript
    function changeColor() {
        // Body 
    }
    ```
