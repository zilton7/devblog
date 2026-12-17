---
title: "Phlex vs. ViewComponent: The Battle for the Future of Rails UI"
categories: selfnote
tags: [rails, ruby, frontend, architecture]
image:
 path: /assets/images/2026-12-17-Phlex-Vs-Viewcomponent-The-Battle-For-The-Future-Of-Rails-Ui/feature.webp
---

For years, the Rails community was stuck in a "partial" trap. We built our UIs using ERB, which meant mixing HTML tags, Ruby logic, and instance variables inside a template file that felt increasingly like spaghetti. 

If you wanted a better way, your only real option was to switch to a JavaScript framework like React. 

But in 2026, we don't have to choose between "messy ERB" and "heavy JavaScript." We have **Ruby-first UI libraries**. The two titans in this space are **ViewComponent** (the industry standard) and **Phlex** (the high-speed challenger).

If you are a solo developer trying to clean up your Rails 8 views, you’ve probably asked: *Which one should I actually learn?* 

Here is the honest breakdown of how they compare.

---

## 1. ViewComponent: The "GitHub" Standard

Created by the team at GitHub, **ViewComponent** is the undisputed heavyweight champion of the Rails world. It is the framework that proved that UI components belong in Ruby classes.

### How it works:
You define a Ruby class that inherits from `ViewComponent::Base`, and it pairs with a standard `.html.erb` template.

```ruby
# app/components/button_component.rb
class ButtonComponent < ViewComponent::Base
  def initialize(text:)
    @text = text
  end
end
```

### Why it wins:
* **The Ecosystem:** If you need a library of pre-built UI components, ViewComponent has the most support. Libraries like `polaris_view_components` are built entirely on top of it.
* **Easy Migration:** Because it still uses `.html.erb` files, you can migrate an existing app to ViewComponent without learning a new templating language.
* **Maturity:** It is battle-tested by some of the largest Rails apps on the planet.

---

## 2. Phlex: The Pure Ruby Performance Engine

**Phlex** takes a different approach. It asks: *Why are we still using ERB at all?* 

In Phlex, there are no template files. You write your HTML using pure Ruby methods. 

### How it works:
```ruby
# app/views/components/button.rb
class Button < Phlex::HTML
  def initialize(text:)
    @text = text
  end

  def template
    button(class: "bg-blue-500 text-white p-2 rounded") { @text }
  end
end
```

### Why it wins:
* **Blazing Speed:** Because there is no template file to parse and compile, Phlex is significantly faster than both ERB and ViewComponent.
* **No Context Switching:** You never leave the Ruby language. You don't have to switch between HTML and Ruby; it’s all just Ruby.
* **Ruby Power:** Since your entire view is just a class, you can use standard Ruby inheritance, mixins, and methods to share logic in a way that feels 100% natural to a Rubyist.

---

## Comparison: The Key Differences

| Feature | ViewComponent | Phlex |
| :--- | :--- | :--- |
| **Templates** | Uses standard `.html.erb` | Pure Ruby classes |
| **Speed** | Fast | Blazing Fast |
| **Ecosystem** | Massive (Shopify, GitHub) | Growing/Niche |
| **Learning Curve** | Low (if you know Rails) | Medium (new syntax) |
| **Testing** | Excellent (Unit/Capybara) | Excellent (Unit/Capybara) |

---

## The Verdict: Which one is right for you?

### Choose ViewComponent if:
You are working on a large, established team or a complex application where you want to stick as close to "Standard Rails" as possible. You want the peace of mind that comes with using the industry standard, and you want to use existing libraries like `Lookbook` or pre-built UI kits without any friction.

### Choose Phlex if:
You are a solo developer or a "Rubyist" who finds ERB ugly and slow. If you want a setup where your code is as concise as possible and you never want to see an `<% %>` tag ever again, Phlex is a dream. It turns your UI into a clean, object-oriented system that feels like "real" programming.

## My Strategy

Personally, I use **Phlex** for my new side projects because I love the speed and the "Pure Ruby" feel. It makes my codebase feel very lightweight and easy to navigate. But if I were building a massive enterprise platform tomorrow, I would still reach for **ViewComponent** just for the sheer number of community-maintained UI kits available.

Either way, you win. Moving away from messy partials to a component-based system will make your Rails app feel professional, modular, and easy to maintain.

***

*Are you Team ERB, Team ViewComponent, or have you joined the Phlex revolution? Let me know in the comments! 👇*