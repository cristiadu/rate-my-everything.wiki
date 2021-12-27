## Introduction

The initial design proposed for the application follows an initial draft of the UI based on the requirements defined by me when having the idea for an MVP.


## Design Draft: 1st Interaction

![First draft for Initial Layout](https://raw.githubusercontent.com/cristiadu/rate-my-everything/RME-22/docs/layout/drafts/initial-page-draft-1.jpg)

## Final Results

`In Progress`

Code: https://github.com/cristiadu/rate-my-everything/pull/23

## Thoughts while implementing it.

- I'm using [Bulma](https://bulma.io/) and [bulma-react-components](https://react-bulma.dev/en/storybook) for building UI responsive components. It's a good CSS library with plenty of helper tools to implement a good design.
  - Using `bulma-react-components` is not as intuitive as one might like, although it's still pretty good.
- I might need another Github Issue Template for just creating the initial `Storybook` components.
  - To have a proper view on how to develop this MVP, I decided to create the components individually in `React.js` beforehand and alter the layout based on the backend later on, not the opposite (and not developing each feature entirely individually as well). This will be better to keep motivation and a proper view on what the future goals might be.
- Maybe I'll use lambda functions for the backend as it doesn't seem too complicated when looking from the UI perspective.
  - It makes the code a bit easier to maintain too, as each operation would be indiivdual and not affect the whole system.
- Configured `ESLint` to follow the best Typescript practices as well, with some of my personal preference also applied to the rules.