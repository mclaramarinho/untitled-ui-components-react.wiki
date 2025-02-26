## Step-by-step guide to setup development environment

1. Clone the project
2. On the project location, run `npm i`
3. To run storybook: `npm run sb`
4. To build the project: `npm run rollup` 
5. To create a new component: `npm run create-component <component-name-like-this>`

## Folder structure:

**.github** >> github-specific files

**.scripts** >> custom scripts created for the project

**.storybook** >> storybook configuration folder

**dist** >> lib build

**src** >> where you write the code to be built later

> **components** -> component codes (tsx, storybook stories, scss modules, component-specific types)

> **exceptions** -> exception classes created to handle errors

> **hooks** -> react hooks folder

> **stories** -> has auxiliary resources for storybook stories

> **styles** -> global styles configuration 

> **types** -> global types 

> **utils** -> useful resources 


## Create a component
We automated component creation by creating a shell script that creates all the files need with boilerplate code.

To run this script: `npm run create-component <component-name-like-this>`

### Component naming conventions:
- Starts with Untitled
- To run the script, must be written like this: untitled-component-name



