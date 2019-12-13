## Developing, testing and building

Please refer to the app [README](https://github.com/kiigame/kged/blob/develop/kged/README.md) for information about running the development server, building the production package and running tests.

## Architecture

### Application architecture

The following diagram describes the architecture and general data flow of the application.

![Component architecture diagram](https://github.com/kiigame/kged/blob/develop/docs/assets/app-architecture-diagram.png?raw=true "App architecture diagram")

In the application, the React components call action creators (through user interactions) which dispatch actions to reducers and middleware. Reducers update the store state while middleware control global window event handlers and provide utilities for debug logging. The store state and component state is synchronized using React-Redux's `connect` function, mapping the data and events between the two.

### React component architecture

The following diagram describes the architecture of the React components. 

![Component architecture diagram](https://github.com/kiigame/kged/blob/develop/docs/assets/react-component-architecture.png?raw=true "React component diagram")


## Tools

- [React](https://reactjs.org/)
- [Create React App](https://github.com/facebook/create-react-app)
- [Redux](https://redux.js.org/)
- [Redux Thunk](https://github.com/reduxjs/redux-thunk)
- [Formik](https://jaredpalmer.com/formik/)
- [React Select](https://react-select.com/home)
- [JSZip](https://stuk.github.io/jszip/)
- [Bootstrap](https://getbootstrap.com/)
- [FontAwesome](https://fontawesome.com/)
- [Cypress](https://www.cypress.io/)