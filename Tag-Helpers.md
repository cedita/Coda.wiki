`Coda.WebCore` adds a few tag helpers to assist in some basic development tasks.

# Getting Started
To get started with Coda's tag helpers, add the NuGet Package (`Coda.WebCore`) and then add the following line to your `_ViewImports.cshtml` file:

    @addTagHelper *, Coda.WebCore

# Tag Helpers
## Class If Route [`<li>`]
Class If will add the class specified in `class-if-value` to any `<li>` element where the routes match.

(Note that this replaces `active-if`, replace any references to `active-if` with `class-if` and add `class-if-value="active"` to replicate functionality)

Available Attributes:
* `class-if-area` - Match a specific Area
* `class-if-controller` - Match a specific Controller
* `class-if-action` - Match a specific Action
* `class-if-page` - Match a specific Page (note that Pages match with a prefix of '/', but this will be automatically added if you forget)
* `class-if-value` - Class to add to the class attribute if matched
* `class-if-mode` [`Match`, `Negated`] (Default `Match`) - Whether conditions must be met, or not
* `class-if-operator` [`And`, `Or`] (Default `And`) - Whether ALL conditions must be met (`And`) or ANY condition

## Remove If Route [`<<any>>`]
Remove If can be used to remove elements, and, when negated, show elements based on certain routing parameters.

Available Attributes:
* `remove-if-area` - Match a specific Area
* `remove-if-controller` - Match a specific Controller
* `remove-if-action` - Match a specific Action
* `remove-if-page` - Match a specific Page (note that Pages match with a prefix of '/', but this will be automatically added if you forget)
* `remove-if-mode` [`Match`, `Negated`] (Default `Match`) - Whether conditions must be met, or not
* `remove-if-operator` [`And`, `Or`] (Default `And`) - Whether ALL conditions must be met (`And`) or ANY condition

# Examples
Below are a few examples.

## Bootstrap Navigation
When you're using Bootstrap, the navigation comes with a default `active` class and a suggestion for a screenreader-only element to help with assisted users to navigate your site correctly.

An example utilising Coda's tag helpers is below:

    <ul class="navbar-nav mr-auto">
        <li class="nav-item" class-if-value="active" class-if-controller="Home">
            <a class="nav-link" asp-area="" asp-controller="Home" asp-action="Index">
                Home
                <span remove-if-controller="Home" remove-if-mode="Negated" class="sr-only">(current)</span>
            </a>
        </li>
        <li class="nav-item" class-if-value="active" class-if-controller="Account">
            <a class="nav-link" asp-area="" asp-controller="Account" asp-action="Index">
                Account
                <span remove-if-controller="Account" remove-if-mode="Negated" class="sr-only">(current)</span>
            </a>
        </li>
        <li class="nav-item" class-if-value="active" class-if-area="Payments">
            <a class="nav-link" asp-area="Management" asp-controller="Home" asp-action="Index">
                Management
                <span remove-if-area="Management" remove-if-mode="Negated" class="sr-only">(current)</span>
            </a>
        </li>
    </ul>