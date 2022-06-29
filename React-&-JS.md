## Reading References

[Callbacks](https://github.com/maxogden/art-of-node#callbacks)

[Curly braces in jsx](https://javascript.plainenglish.io/curly-braces-versus-parenthesis-in-reactjs-4d3ffd33128f)

[TypeScript Cheat Sheets](https://www.typescriptlang.org/cheatsheets)

[React TypeScript Cheat Sheet](https://github.com/typescript-cheatsheets/react#reacttypescript-cheatsheets)

[React TypeScript Docs](https://react-typescript-cheatsheet.netlify.app/docs/basic/setup)

## Class components vs. Functional components

[https://reactjs.org/docs/components-and-props.html](https://reactjs.org/docs/components-and-props.html)

[https://fettblog.eu/typescript-react/components/](https://fettblog.eu/typescript-react/components/)

## Conditional Rendering

[https://reactjs.org/docs/conditional-rendering.html](https://reactjs.org/docs/conditional-rendering.html)

# API Requests

[fetch async/await to interact with API](https://dmitripavlutin.com/javascript-fetch-async-await/)

...

# REACT SETUP

## Create react app typescript

[https://create-react-app.dev/docs/getting-started/](https://create-react-app.dev/docs/getting-started/)

- Use powershell, always had subpar experience with Bash / Mintty for this
- Create within desired directory

```jsx
npx create-react-app my-app --template typescript
```

- If you wish to add TypeScript to existing React app
```jsx
npm install --save typescript @types/node @types/react @types/react-dom @types/jest
```

## Troubleshooting

- Won't install react app

1) Uninstall `create-react-app` globally so that it always uses the latest version
```jsx
npm uninstall -g create-react-app
```
2) If getting connection error, then set registry config as follows
```jsx
npm config set registry http://registry.npmjs.org/
```
3) After install revert to 
```jsx
npm config set registry https://registry.npmjs.org/
```

## Formatting

### *.eslint*

Add .eslintrc.json to the frontend folder, install prettier extension and add the following:

```jsx
{
    "extends": ["react-app","prettier"],
	"plugins": ["prettier"],
	"rules": {
	"prettier/prettier": [
        "error",
        {
            "endOfLine": "auto"
        }
    ]
	}
}
```

### *Prettier*

Add .prettierrc.json to the frontend folder and add the following:

```jsx
{
    "printWidth": 80,
    "singleQuote": true,
    "semi": true,
    "tabWidth": 2,
    "trailingComma": "all",
    "endOfLine": "auto"
}
```

We are going to add Prettier to our project by following these steps in
Visual Studio Code:

- Install Prettier in vs code extensions
- File -> Preferences -> Settings, under format make default formatter Prettier and set to format on save

Make sure you are in the frontend directory and execute the following
command to install Prettier:

```jsx
npm install prettier --save-dev
```

Now, we want Prettier to take responsibility for the style rules of
ESLint. Let's install some npm packages that will do this:

```jsx
npm install eslint-config-prettier eslint-plugin-prettier --save-dev
```

eslint-config-prettier disables ESLint rules that conflict with Prettier.
Here, eslint-plugin-prettier is an ESLint rule that formats code using
Prettier.

## Adding Emotion library

[https://emotion.sh/docs/install](https://emotion.sh/docs/install)

- Install `emotion` components

```jsx
npm install --save @emotion/react
npm install -save @emotion/styled
```

Import into .tsx files

```jsx
/** @jsxImportSource @emotion/react */
import { jsx, css } from '@emotion/react'
```

Then add the following to tsconfig.json

```jsx
"types": ["@emotion/react/types/css-prop"]
```

# Function based Components

## Component Props

Components can have *props* to allow consumers to pass parameters into them, just like we pass parameters into a JavaScript function.

*The word **props** is short for properties.*

```tsx
import { FC } from 'react';
/** @jsxImportSource @emotion/react */
import { css, jsx } from '@emotion/react';
import { gray5, accent2 } from './Styles';
import { QuestionData } from './QuestionData';

interface Props {
  data: QuestionData[];
}

export const QuestionList: FC<Props> = ({ data }) => (
  <ul
    css={css`
      list-style: none;
      margin: 10px 0 0 0;
      padding: 0px 20px;
      background-color: #fff;
      border-bottom-left-radius: 4px;
      border-bottom-right-radius: 4px;
      border-top: 3px solid ${accent2};
      box-shadow: 0 3px 5px 0 rgba(0, 0, 0, 0.16);
    `}
  >
    {props.data.map((question) => (
      <li key={question.questionId}></li>
    ))}
    <li
      css={css`
        border-top: 1px solid ${gray5};
        :first-of-type {
          border-top: none;
        }
      `}
    ></li>
  </ul>
);
```

Note that we're referencing the data prop and calling a map function nested inside the List component. map iterates through the items in the array, calling the function passed to it for each item. So, we iterate through the questions that are passed into QuestionList and render a li HTML element for each array item.

Notice the key prop we pass into the li element. The key prop helps React detect when the element changes or is added or removed. Where we output content in a loop, in React, it is good practice to apply this prop and set it to a unique value within the loop so that React can distinguish it from the other elements during the rendering process. If we don't provide a key prop, React will unnecessarily rerender this element, which makes the rendering process slower.

**Destructuring**

```tsx
export const QuestionList: FC<Props> = ({ data }) => (
  <ul...
```

Destructuring is a special syntax that allows us to unpack objects or arrays into variables.

## Optional and default props

A prop can be optional so that the consumer doesn't necessarily have to pass it into a component. For example, we could have an optional prop in the Question component that allows a consumer to change whether the content of the question is rendered or not

## Component State

Components can use what is called state to have the component rerender when a variable in the component changes. This is crucial for implementing interactive components. For example, when filling out a form, if there is a problem with a field value, we can use state to render information about that problem. State can also be used to implement behavior when external things interact with a component, such as a web API.

### Asynchronous Operations

### Promise

[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

A promise is a JavaScript object that represents the eventual completion (or failure) of an asynchronous operation and its resulting value. The Promise type in TypeScript is like the Task type in .NET.

### Hooks

[https://reactjs.org/docs/hooks-intro.html](https://reactjs.org/docs/hooks-intro.html)

### useEffect to execute logic

The useEffect hook is a function that allows a side effect, such as fetching data, to be performed in a component. The function takes in two parameters, with the first parameter being a function to execute. The second parameter determines when the function in the first parameter should be executed. This is defined in an array of variables that, if changed, results in the first parameter function being executed. If the array is empty, then the function is executed only when the component is mounted into the DOM.

```tsx
import React, { FC, useEffect, useState } from 'react';
import { Route, RouteComponentProps } from 'react-router-dom';
import { Page } from './Page';
import { QuestionData, getQuestion } from './QuestionData';
/** @jsxImportSource @emotion/react */
import { css, jsx } from '@emotion/react';
import { gray3, gray6 } from './Styles';

interface RouteParams {
    questionId: string;
}

export const QuestionPage: FC<RouteComponentProps<RouteParams>> = ({
    match,
}) => {
    const [question, setQuestion] = useState<QuestionData | null>(null);
    useEffect(() => {
        const doGetQuestion = async (questionId: number) => {
            const foundQuestion = await getQuestion(questionId);
            setQuestion(foundQuestion);
        };
        if (match.params.questionId) {
            const questionId = Number(match.params.questionId);
            doGetQuestion(questionId);
        }
    }, [match.params.questionId]);

    return <Page>Question Page {match.params.questionId}</Page>;
};
```

### useState to implement component state

The useState function returns an array containing the state variable in the first element and a function to set the state in the second element. The initial value of the state variable is passed into the function as a parameter. The TypeScript type for the state variable can be passed to the function as a generic type parameter.

```tsx
/** @jsxImportSource @emotion/react */
import { css, jsx } from '@emotion/react';
import React from 'react';
import { PrimaryButton } from './Styles';
import { QuestionList } from './QuestionList';
import { getUnansweredQuestions, QuestionData } from './QuestionData';
import { Page } from './Page';
import { PageTitle } from './PageTitle';
import { useEffect, useState } from 'react';

const renderQuestion = (question: QuestionData) => <div>{question.title}</div>;

export const HomePage = () => {
    const [questions, setQuestions] = useState<QuestionData[] | null>(null);
    const [questionsLoading, setQuestionsLoading] = useState(true);

    useEffect(() => {
        const doGetUnansweredQuestions = async () => {
            const unansweredQuestions = await getUnansweredQuestions();
            setQuestions(unansweredQuestions);
            setQuestionsLoading(false);
        };
        doGetUnansweredQuestions();
    }, []);
    return (
        <Page>
            <div
                css={css`
                    display: flex;
                    align-items: center;
                    justify-content: space-between;
                `}
            >
                <PageTitle>Unanswered Questions</PageTitle>
                <PrimaryButton>Ask a question</PrimaryButton>
            </div>
            {questionsLoading ? (
                <div
                    css={css`
                        font-size: 16px;
                        font-style: italic;
                    `}
                >
                    Loading...
                </div>
            ) : (
                <QuestionList data={questions || []} />
            )}
        </Page>
    );
};
```

Notice that we have destructured the array that's returned from  useState into a state variable called questions, which is initially  null, and a function to set the state called setQuestions.  **

*We can destructure arrays to unpack their contents, just like we did previously with  objects.*

**Notice that we have also used a union type for the type of the  questions state variable.

*A **union type** is a way of specifying that a type can be one of multiple types. The  different types in the union are separated by a pipe character (|).*

**So, the type of the questions state variable is an array of QuestionData or  null.

The HomePage component is what is called a container component, with QuestionList and Question being presentational components. Container components are responsible for how things work, fetching any data from a web API, and managing state. Presentational components are responsible for how things look. Presentational components receive data via their props and also have property event handlers so that their containers can manage user interactions.

### **Handling events**

JavaScript events are invoked when a user interacts with a web app. For  example, when a user clicks a button, a click event will be raised from that  button. We can implement a JavaScript function to execute some logic  when the event is raised. This function is often referred to as an **event  listener**.  

*In JavaScript, event listeners are attached to an element using its addEventListener  method and removed using its removeEventListener method.*  React 

allows us to declaratively attach events in JSX using function props,  without the need to use addEventListener and removeEventListener. In this section,  we are going to implement a couple of event listeners in React.

Event listeners in JSX can be attached using a function prop that is named with on before the native JavaScript event name in camel case. So, a native click event can be attached using an onClick function prop. React will automatically remove the event listener for us before the element is destroyed.

---
# React Redux
(https://react-redux.js.org/introduction/why-use-react-redux)

- Run the following

```bash
npm install react-redux
npm install @types/react-redux
```

# React Router

[https://reactrouter.com/web/guides/quick-start](https://reactrouter.com/web/guides/quick-start)

Make sure the frontend project is open in Visual Studio Code and enter the following command to install React Router in the Terminal:

```tsx
npm install react-router-dom
```

Install the TypeScript types for React Router using the following command:

```tsx
npm install @types/react-router-dom --save-dev
```

## Implementing Links

...

## Programmatic Navigation

```tsx
import { RouteComponentProps } from 'react-router-dom';
```

This will give us access to a history object, which can be used to programmatically navigate. The history object in React Router keeps track of the locations that have been visited in the app and contains quite a few different properties and methods. The push method pushes a new entry into the history stack and performs navigation to the location that's passed in as a parameter.

### Route Paths with Parameters

```tsx
<Route
	path="/questions/:questionId"
	component={QuestionPage}
/>
```

Route parameters are defined in the path with a colon in front of them. The value of the parameter is then available in RouteComponentProps in the params object, within a match object.

### Fragment

In React, a component can only return a single element. This rule applies to conditional rendering logic where there can be only a single parent React element being rendered. React Fragment allows us to work around this rule because we can nest multiple elements within it without creating a DOM node.

```tsx
{question !== null && (
    <Fragment>
        <p
            css={css`
                margin-top: 0px;
                background-color: white;
            `}
        >
            {question.content}
        </p>
    </Fragment>
)}
```

# Using query parameters

A query parameter is part of the URL that allows additional parameters to  be passed into a path. For example, /search?criteria=typescript has a query  parameter called criteria with a value of typescript.

*React Router gives us access to all the query parameters in a search string inside the  location object.*

The search string from React Router for the /search?criteria=type path  is ?criteria=type. So, we need to parse this string in order to get the  criteria value. We use the native URLSearchParams JavaScript function to  do this.

```tsx
import { FC, useState, useEffect } from 'react';
import { RouteComponentProps } from 'react-router-dom';
import { Page } from './Page';
import { QuestionList } from './QuestionList';
import { searchQuestion, QuestionData } from './QuestionData';
/** @jsxImportSource @emotion/react */
import { css, jsx } from '@emotion/react';

export const SearchPage: FC<RouteComponentProps> = ({ location }) => {
    const [questions, setQuestions] = useState<QuestionData[]>([]);
    const searchParams = new URLSearchParams(location.search);
    const search = searchParams.get('criteria') || '';

    useEffect(() => {
        const doSearch = async (criteria: string) => {
            const foundResults = await searchQuestion(criteria);
            setQuestions(foundResults);
        };
        doSearch(search);
    }, [search]);

    return (
        <Page title="Search Results">
            {search && (
                <p
                    css={css`
                        font-size: 16px;
                        font-style: italic;
                        margin-top: 0px;
                    `}
                >
                    for "{search}"
                </p>
            )}
            <QuestionList data={questions} />
        </Page>
    );
};
```

# Lazy Loading Routes

At the moment, all the JavaScript for our app is loaded when the app first loads. This is fine for small apps, but for large apps, this can have a negative impact on performance. There may be large pages that are rarely used in the app that we want to load the JavaScript for on demand. This process is called lazy loading.

The lazy function in React lets us render a dynamic import as a regular component. A dynamic import returns a promise for the requested module that is resolved after it has been fetched, instantiated, and evaluated.

```tsx
**<Route path="/ask">
    <Suspense
        fallback={
            <div
                css={css`
                    margin-top: 100px;
                    text-align: center;
                `}
            >
                Loading...
            </div>
        }
    >
        <AskPage />
    </Suspense>**
```

The Suspense fallback prop allows us to render a component while the AskPage is loading. So, we are rendering a Loading... message while the AskPage component is being loaded.

---

# Working with Forms

## Understanding controlled components

In React, we can use what is called controlled components to implement a form. A controlled component has its value synchronized with the state in React.

withRouter higher-order component allows you to get access to the history object’s properties and the closest <Route>'s match. withRouter will pass updated match, location, and history props to the wrapped component whenever it renders.

```tsx
/** @jsxImportSource @emotion/react */
import { css, jsx } from '@emotion/react';
import React, { ChangeEvent, FC, useState } from 'react';
import { UserIcon } from './Icons';
import { fontFamily, fontSize, gray1, gray2, gray5 } from './Styles';
import { Link, RouteComponentProps, withRouter } from 'react-router-dom';

export const Header: FC<RouteComponentProps> = ({ history, location }) => {
    const searchParams = new URLSearchParams(location.search);
    const criteria = searchParams.get('criteria') || '';

    const [search, setSearch] = useState(criteria);

    const handleSearchInputChange = (e: ChangeEvent<HTMLInputElement>) => {
        setSearch(e.currentTarget.value);
    };
    return (
        <div
            ...
            <form>
                <input
                    type="text"
                    placeholder="Search..."
                    value={search}
                    onChange={handleSearchInputChange}
                    css={css`
                        box-sizing: border-box;
                        font-family: ${fontFamily};
                        font-size: ${fontSize};
                        padding: 8px 10px;
                        border: 1px solid ${gray5};
                        border-radius: 3px;
                        color: ${gray2};
                        background-color: white;
                        width: 200px;
                        height: 30px;
                        :focus {
                            outline-color: ${gray5};
                        }
                    `}
                ></input>
            </form>
            ...
        </div>
    );
};

export const HeaderWithRouter = withRouter(Header);
```

```tsx
import { HeaderWithRouter as Header } from './Header';
```

## React Context

A React context is a way to pass data through the component tree without passing it through component props. A context is created and provided at the appropriate place in the component tree for other components lower in the tree to consume:

![Untitled](https://user-images.githubusercontent.com/48065693/163269361-051a724e-8a47-435c-9fee-9f5329a828fe.png)

The preceding diagram shows several components in a tree. A context called FormContext has been created and provided within the Form component via the Provider component within FormContext. Every component beneath FormContext.Provider in the component tree can consume FormContext via the Consumer component within FormContext. Components A, B, C, D, E, and F cannot consume FormContext because they are not beneath FormContext.Provider.