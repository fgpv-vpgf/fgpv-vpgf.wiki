

# Angular

[https://angularjs.org/](https://angularjs.org/)

## Some History

> AngularJS was born in 2009 as a part of a larger commercial product, called GetAngular. Shortly after, Misko Hevery, one of the engineers who founded GetAngular, managed to recreate a web application that consisted of 17 thousand lines of code and took 6 months to develop in a mere 3 weeks using just GetAngular. Reducing the size of the application to just about 1,000 lines of code convinced Google to start sponsoring the project, turning it into the open-source project.

There are many proven JS frameworks but **AngularJS** is by far the most popular one with the largest community around it. Some facts: as of August 16, 2014:

| **Metric** | **AngularJS** | **Backbone.js** | **Ember.js** |
| --- | --- | --- | --- |
| Stars on Github | 27.2k | 18.8k | 11k |
| Third-Party Modules | 800 [ngmodules](https://ngmodules.org) | 236 [backplugs](https://backplug.io/) | 21 [emberaddons](https://emberaddons.com/) |
| StackOverflow Questions | 49.5k | 15.9k | 11.2k |
| YouTube Results | ~75k | ~16k | ~6k |
| GitHub Contributors | 928 | 230 | 393 |
| Chrome Extension Users | 150k | 7k | 38.3k |

and Google trends up to the present:

![](http://i.imgur.com/KeOLZID.png)

Pasted from < [https://www.google.com/trends/explore?hl=en-US#q=ember.js%2C%20angularjs%2C%20backbone.js%2C%20Reactjs&cmpt=q&tz=Etc%2FGMT%2B4](https://www.google.com/trends/explore?hl=en-US#q=ember.js%2C%20angularjs%2C%20backbone.js%2C%20Reactjs&cmpt=q&tz=Etc%2FGMT%2B4)>

## Why use Angular?

### Angular is a MV* framework

At this point, **RAMP** doesn't use a proper framework except for the limited scaffoldings provided by **Dojo** AMD model. **GeoCanViz** uses a variation of **MV*** ( **Model View Whatever** ) model but without any supporting framework library.

Using a good framework just makes sense.

### "Full Stack"

**AngularJS** is a complete framework, with all the pieces needed for a webapp already included.

**Backbone** ( **Exoskeleton** ), for example, is a meta-framework, with just a "backbone" needed for a project. All the architectural decisions are left to the developers - memory management, layout management, application structure, global event bus, routing, testing.

There are tons of plugins for **Backbone** to do all those things: [https://github.com/jashkenas/backbone/wiki/Extensions%2C-Plugins%2C-Resources](https://github.com/jashkenas/backbone/wiki/Extensions%2C-Plugins%2C-Resources). However, many plugins are intended to solve a similar problem and we would need to pick one plugin out of many for each job.

This means we would need to make LOTS of decisions and there is an overhead in making a decision which plugin to use. We would need to:

- assess the level of support for a plugin,

- look at the amount of tests this plugin has,
- check if there is a community behind this plugin,

- research if a lot of people in the wild know about it and know how to use it,

- etc.

**AngularJS** has all this provided - no need for expensive decision making on what JS plugin to use and fewer opportunities for analysis paralysis due to overwhelming number of choices.

Additionally, there is an **AngularUI** companion framework providing _additional_ functionality if you need it, like a **Bootstrap** written in pure **AngularJS** and **UI-Router**  to manage nested app states and views.

## Desktop Installation

The application currently requires node.js in the version 5 flavour.  `v5.10.1` seems to be treating people well.

After cloning the repository, and ensuring the proper version of node.js is installed, running the command `npm install` will download dependencies.  In the case where the app is not building correctly, a first attempt at troubleshooting should be to delete the `node_modules` folder entirely and re-do the `npm install`

## Additional Tools

### Development

#### Angular-esri-map

An **Angular** wrapper for **ESRI map** component, written by **ESRI** : [https://github.com/Esri/angular-esri-map](https://github.com/Esri/angular-esri-map)

Abstracting **ESRI** classes to services;

Another article on the topic: [http://justinchmura.com/2014/06/16/using-angularjs-esri-javascript-api/](http://justinchmura.com/2014/06/16/using-angularjs-esri-javascript-api/)

#### Material Design for AngularJS

Wonderful addition to **AngularJS** is **Angular Material Design** developed by the Angular team: [https://github.com/angular/material/](https://github.com/angular/material/)

> The Angular Material project is an implementation of Material Design in Angular.js. This project provides a set of reusable, well-tested, and accessible UI components based on the Material Design system

Pasted from < [https://material.angularjs.org/latest/#/](https://material.angularjs.org/latest/#/)>

One important aspect to note here: **Angular Material** components have **amazing keyboard support**. This is extremely important for our project as we strive for best possible experience for all users.

**Angular Material** actually started with poor accessibility, but through the efforts of accessibility experts it got extremely good. [http://marcysutton.com/angularjs-material-design-ngaria/](http://marcysutton.com/angularjs-material-design-ngaria/)

#### AngularUI (UI-router, Bootstrap, etc.)

The companion suite for **AngularJS** framework: [https://angular-ui.github.io/](https://angular-ui.github.io/)

Written by Angular community and very popular. **UI-Router** is considered a de-facto solution over native **ngRouter** for all routing in the app.

#### Starter Code

There are a number of starting points with **AngularJS** we can take. Angular Seed ( [https://github.com/angular/angular-seed](https://github.com/angular/angular-seed)), for example, is an application skeleton for an **AngularJS** app.

### Guidelines

#### Style Guide

There is a wonderful, all-including, although an opinionated, **Angular Style Guide** by **John Papa** (author of several Angular courses on Pluralsight): [https://github.com/johnpapa/angular-styleguide](https://github.com/johnpapa/angular-styleguide). It includes **JSHint** and **JSCS** configuration for linting code as well.

#### Commit Guidelines

Apart from Style Guides, contributing guidelines are also important. Having consistency in commit messages helps not only automate generating of comprehensive release notes.   [https://github.com/angular/angular.js/blob/master/CONTRIBUTING.md](https://github.com/angular/angular.js/blob/master/CONTRIBUTING.md)

See how awesome auto-generated changelog looks:

[https://github.com/angular/angular.js/blob/master/CHANGELOG.md](https://github.com/angular/angular.js/blob/master/CHANGELOG.md)

### Documentation Generation

**RAMP** uses now deprecated **YUIDocs** to generate API Documentation. Since it has been discontinued and although it's supported by the community at the moment, this support is bound to be dropped. This is a good time to pick an alternative documentation generator.

**GeoCanViz** does not seem to generate API docs at the moment.

**Dgeni**, developed by Angular team and used by **AngularJS** and **Protractor**, might be a good candidate [https://github.com/angular/dgeni](https://github.com/angular/dgeni).

### Testing

#### Karma + Jasmine + Protractor

> **Angular** is written with testability in mind.

Angular team has developed two testing tools - **Karma** and **Protractor** specifically to test Angular applications, although both can be used to test non-Angular applications. Angular Developer Guide ( [https://docs.angularjs.org/guide](https://docs.angularjs.org/guide)) suggests using **Karma** and **Jasmine** for unit testing ( [https://code.angularjs.org/1.4.1/docs/guide/unit-testing](https://code.angularjs.org/1.4.1/docs/guide/unit-testing)) and **Protractor** for end-to-end or UI testing ( [https://code.angularjs.org/1.4.1/docs/guide/e2e-testing](https://code.angularjs.org/1.4.1/docs/guide/e2e-testing)). These are de-factor Angular testing tools.

**ESRI** example repo on how to test **ArcGIS** Jsapi code with Karma and **Jasmine**: [https://github.com/tomwayson/esri-karma-tutorial](https://github.com/tomwayson/esri-karma-tutorial)

Here's a helpful article explaining differences between test runner, testing framework, and assertion library: [http://amzotti.github.io/testing/2015/03/16/what-is-the-difference-between-a-test-runner-testing-framework-assertion-library-and-a-testing-plugin/](http://amzotti.github.io/testing/2015/03/16/what-is-the-difference-between-a-test-runner-testing-framework-assertion-library-and-a-testing-plugin/)

Karma: [http://karma-runner.github.io/0.12/index.html](http://karma-runner.github.io/0.12/index.html)

Jasmine: [http://jasmine.github.io/](http://jasmine.github.io/)

Protractor: [https://angular.github.io/protractor/#/](https://angular.github.io/protractor/#/)

## Resources

### API Docs

Angular has complete and comprehensive API documentation: [https://code.angularjs.org/1.4.1/docs/api](https://code.angularjs.org/1.4.1/docs/api)

### Learning Angular

#### Pluralsight Courses (paid) (in suggested watching order)

[http://www.pluralsight.com/courses/angular-big-picture](http://www.pluralsight.com/courses/angular-big-picture)

[http://www.pluralsight.com/courses/angularjs-directive-fundamentals](http://www.pluralsight.com/courses/angularjs-directive-fundamentals)

[http://www.pluralsight.com/courses/angularjs-services-in-depth](http://www.pluralsight.com/courses/angularjs-services-in-depth)

[http://www.pluralsight.com/courses/angularjs-patterns-clean-code](http://www.pluralsight.com/courses/angularjs-patterns-clean-code)

[http://www.pluralsight.com/courses/angular-best-practices](http://www.pluralsight.com/courses/angular-best-practices)

#### CodeSchool (free)

Free interactive, introductory Angular course: [http://campus.codeschool.com/courses/shaping-up-with-angular-js/](http://campus.codeschool.com/courses/shaping-up-with-angular-js/)

#### Reads (free)

Interactive Angular course: [http://www.learn-angular.org/](http://www.learn-angular.org/)

Compilation of Angular resources by topics: [https://thinkster.io/a-better-way-to-learn-angularjs/](https://thinkster.io/a-better-way-to-learn-angularjs/)

Official Angular Tutorial: [https://code.angularjs.org/1.4.1/docs/tutorial](https://code.angularjs.org/1.4.1/docs/tutorial)

Official Angular Development Guide: [https://code.angularjs.org/1.4.1/docs/guide](https://code.angularjs.org/1.4.1/docs/guide)

Angular Style Guide by John Papa (companion to Angular JS Clean Code video course): [https://github.com/johnpapa/angular-styleguide](https://github.com/johnpapa/angular-styleguide)

Another gigantic compilation of Angular resources, both free and paid (go trough the previous resources before diving in there :D): [https://github.com/jmcunningham/AngularJS-Learning](https://github.com/jmcunningham/AngularJS-Learning)