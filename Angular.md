# Angular 2+

## Angular CLI Commands

### Creating new Projects and Libraries

```bash
# Create a new project
ng new project-name

# Create a new library
ng generate library new-library

# Build the library
ng build new-library
```

_NOTE: Libraries can be used locally or deployed to NPM. They must be built first and contain a dist folder before usage._

### Creating Services, Modules, and Components

```bash
# Generate a new component. Use --skipTests as a param to not have unit tests added.
ng g c component-name
```

## Architecture and Best Practices

### Planning the Application Architecture

Angular apps are easier to put together when you have a plan going in, like Lego instructions or a blueprint for a building.

* App overview needs to container overall goals and key requirements
* App features has key features that need to be focused on
* Domain security needs to be flexible and takes into account future plans
* Domain rules contains business rules that the front end must handle
* Logging will require a service, maybe a console log for local and a cloud based logging system for production
* Services and Communication need to define any external services and services within Angular, as well as any HTTP Interceptors needed


For styling rules and guidelines, look at [the Angular Style Guide](https://angular.io/guide/styleguide)

### Organizing Features and Modules

When organizing your folder structure, it is recommended to flatten out your structure and avoid deeply nested components. You can do a hybrid of conventional and flattened structures. You only want to have one module per feature

For routes, you want to separate them out into their own feature-routes.module.ts file and import it into feature.module.ts

Core module should contain singleton services for the application while feature services should go in the features folder. Core should only be imported once, in the app module. To make sure of this, we can use the following:

```ts
export class EnsureModuleLoadedOnceGuard {

  constructor(targetModule: any) {
    if (targetModule) {
      throw new Error (`${targetModule.constructor.name} has already been loaded.
         Import this module in the AppModule only.`);
    }
  }
}
```

Core can also contain components that are used one by the application. _This is not set in stone however and those components can go under shared as well_.

Shared module contains shared pipes, directives, components, widgets of some sort. These components are reused multiple times throughout the application.

### Structuring Components

