# Getting started with Famo.us, Angular.js and Rails

## Introduction

As official [Ruby On Rails](http://rubyonrails.org/) site implies

>
Ruby on Rails® is an open-source web framework that’s optimized
for programmer happiness and sustainable productivity. It lets you
write beautiful code by favoring convention over configuration.
>

And that's totally truth. But Ruby On Rails itself doesn't give you any tools to produce mobile optimized single page application. Here comes Famo.us and Angular.js.

>
Famo.us is a free, open source JavaScript framework that helps you create smooth, complex UIs for any screen.
>

This awesome framework allows us to create cool smooth animations and build friendly user-experience. With it one can build fantastic 3D interactive scenes, meaning the web application will not even look like a web application. It can render to DOM, canvas or WebGL.

Angular.JS is a great framework for building SPAs (single page applications). Sure, one day, you'll want to integrate these in one app.

## Source code

To use this libraries in your projects you can download the source code from official sites ([Famo.us](http://famo.us), [Famo.us/Angular](https://famo.us/integrations/angular/), [Angular.js](https://angularjs.org/)). This is usually the simplest way to make it work. But when the version changes you'll need to change the files with libraries with new versions. And this is a pain.

## Integration with Rails

Sure, you can accept this pain (or don't even care about new versions) but this will let you know about it in some time.. maybe a month, maybe a year, but sure it will.
But we're rubyists here, (aren't we?), so, we've created a simple gem for including Famo.us and integration it with Angular with ease.
Source code can be found here https://github.com/42gems/famous-angular-rails

### Integration of Famo.us with Rails application

To include this gem in your Ruby On Rails application just insert this line to your gemfile:

``` ruby
gem 'famous-angular-rails'
```

Famo.us needs us to establish some initial styles for all the pages, so the view will be shown as expected.
In your application.css file add this line:
```css
/*
 *= require famous-angular
 */
```

To use only Famo.US add this line to your application.js file:

```js
//= require famous
```

Now you're free to use any Famo.us parts in your application.
### Integration of Angular.js and Famo.us with Rails application