---
title: "Upgrading an ASP.NET Core Storefront with Search and Sorting"
description: "Add product search and sorting to an ASP.NET Core Razor Pages storefront using a dedicated catalogue service, search request models and a responsive catalogue interface."
pubDate: "Dec 08 2026"
heroImage: "../../assets/upgrading-an-aspnet-core-storefront-with-search-and-sorting.jpg"
---

Following on from the reusable product cards that were introduced in the [previous article](/blog/upgrading-an-aspnet-core-storefront-with-reusable-product-cards), the storefront catalogue is starting to feel more like a real world e-commerce experience with richly described, categorised products and a more polished user interface. However, as the catalogue grows, there's a new problem to solve: helping customers find what they're looking for.

In this article I'll describe how I added search and sorting capabilities to the Storefront application, enabling customers to search product names and descriptions and reorder results using a range of sort options. Along the way, I refactored the catalogue querying logic into a dedicated service layer and introduced request and result models to support future enhancements.

The result is a more capable catalogue experience and a much stronger foundation for features such as filtering and pagination, which will be covered in future articles.

The code for this article is available in the GitHub repository linked from the site header.

---

## 1 Designing the Search Experience

Before writing any code, I revisited the catalogue mock up that had originally been generated during the product card redesign detailed in the previous article. Although the focus at the time had been the card layout itself, the design also included search, sorting and filtering controls that hadn't yet been implemented.

The design introduced three new concepts:

- A keyword search box
- Product sorting options
- Product filtering

![](../../assets/gemini-generated-product-catalogue.jpg)

Although all three features were ultimately desirable, I decided to focus initially on search and sorting. Together, they formed a suitably sized piece of work that could be implemented and evaluated independently. Filtering was intentionally deferred because it introduces additional user interface and data requirements that would have significantly broadened the scope of this article. It will therefore be covered in the next instalment of the series.

With the desired user experience established, the next challenge was deciding where the search and sorting logic should live.

---

## 2 Refactoring the Catalogue Query

Initially, the product listing page was responsible for loading its own data directly from the database and projecting each product into a `ProductCardViewModel`.

This approach had worked well whilst the page simply displayed a catalogue of products. Search and sorting changed that. The query would now need to adapt based on user input and would eventually need to accommodate filtering and pagination as well.

Rather than allowing the page model to accumulate responsibilities beyond coordinating requests and rendering results, I decided to move the catalogue logic into a dedicated service. This creates a clearer separation between the user interface and the underlying query logic, whilst providing a more natural home for future catalogue related features.

The refactoring also provided an opportunity to formalise the inputs and outputs of the catalogue query, making future enhancements easier to introduce without continually expanding the page model.

### 2.1 Introducing a Catalogue Service

The new service exposes a single operation responsible for retrieving products and applying any search or sorting criteria supplied by the caller.

The service is defined by a simple interface:

```csharp
public interface IProductCatalogueService
{
    Task<ProductSearchResult> SearchAsync(
        ProductSearchRequest request);
}
```

This intentionally small interface reflects the fact that product discovery remains a single use case within the application. The complexity lies within the query implementation rather than the API itself.

### 2.2 Formalising Query Inputs

Search and sorting introduce a number of query parameters that need to be passed to the service layer. Rather than continually expanding the method signature, these values were grouped into a single request model.

```csharp
public sealed class ProductSearchRequest
{
    public string? SearchTerm { get; init; }

    public string SortBy { get; init; } = "name";

    // Additional filtering and pagination
    // properties removed for brevity.
}
```

### 2.3 Introducing a Result Model

The catalogue page requires more than a simple collection of products. It also needs metadata about the search itself, including the total number of matching products.

```csharp
public sealed class ProductSearchResult
{
    public IReadOnlyList<ProductCardViewModel> Products { get; init; }
        = [];

    public int TotalProducts { get; init; }
}
```

---

## 3 Implementing Product Search

With the catalogue service infrastructure in place, the next step was to expose search functionality through the user interface and apply the supplied criteria to the underlying catalogue query.

### 3.1 Updating the Catalogue Interface

The original mock-up positioned the search control within the page header. Whilst this worked well from a visual perspective, the search functionality was only relevant to the product catalogue and would not be required elsewhere in the application.

For that reason, I chose to place the search box directly above the product listing where the context is immediately clear. This also provided a natural location for the sorting controls, allowing both features to be grouped together within a simple catalogue toolbar.

The toolbar was implemented using Bootstrap's grid system, enabling the controls to sit alongside one another on larger screens whilst stacking vertically on smaller devices. This ensured that the catalogue remained usable across a range of screen sizes without requiring a separate mobile implementation.

```HTML
<form method="get" class="mb-4">
  <div class="row">
    <div class="col-md-4">
        <div class="input-group">
            <input  type="search"
                asp-for="SearchTerm"
                class="form-control"
                placeholder="Search products..." />

                <button type="submit"
                        class="btn btn-primary">
                    Search
                </button>
        </div>
    </div>
    <!--sort and filter controls here-->
  </div>
</form>
```

### 3.2 Capturing Search Requests

Once the user interface was in place, the next step was to pass the search criteria through to the catalogue service.

The search form submits its values using the query string, which allows searches to be bookmarked, shared and refreshed without losing state. The Razor Page captures these values using bound properties:

```csharp
[BindProperty(SupportsGet = true)]
public string? SearchTerm { get; set; }
```

These values are populated by the page model and used to construct a `ProductSearchRequest`, which is then passed to the catalogue service:

```csharp
var request = new ProductSearchRequest
{
    SearchTerm = SearchTerm,
};

Catalogue = await _catalogueService
            .SearchAsync(request);
```

### 3.3 Applying Search Criteria

With the search term now flowing through to the catalogue service, the next step was to apply the supplied criteria to the underlying query.

The implementation performs a simple text search across both product names and descriptions:

```csharp
if (!string.IsNullOrWhiteSpace(request.SearchTerm))
{
    var searchTerm = request.SearchTerm
        .Trim()
        .ToLowerInvariant();

    query = query.Where(p =>
        p.Name.ToLower().Contains(searchTerm) ||
        p.Description.ToLower().Contains(searchTerm));
}
```

The query performs a simple text search across both product names and descriptions. The supplied search term is trimmed and normalised to lower case before the filter is applied, ensuring that searches behave consistently regardless of capitalisation or accidental whitespace.

### 3.4 Providing Search Feedback

Once searching was working, the final piece of the user experience was providing feedback about the results returned by the query.

The `ProductSearchResult` model exposes the total number of matching products, allowing a simple summary message to be displayed above the catalogue:

```csharp
@if (!string.IsNullOrWhiteSpace(Model.SearchTerm))
{
    <p class="text-muted">
        Found @Model.Catalogue.TotalProducts products matching
        "<strong>@Model.SearchTerm</strong>"
    </p>
}
```

Displaying the number of matching products helps confirm that the search has been applied and provides immediate feedback when refining search terms.

Using an HTML `search` input provides an additional usability benefit. Modern browsers display a built-in clear button, allowing users to quickly remove the search term without manually deleting the text.

One small issue remained, however. Whilst clearing the search box removed the text, it did not automatically submit the form. This left the catalogue displaying filtered results whilst the search box appeared empty.

To keep the interface responsive, a small JavaScript enhancement was added to detect when the search term was cleared and automatically resubmit the form:

```javascript

document.addEventListener("DOMContentLoaded", () => {

    const searchBox =
        document.getElementById("SearchTerm");

    searchBox.addEventListener("search", () => {

        if (searchBox.value === "") {
            searchBox.form.submit();
        }
    });
});

```

---

## 4 Adding Product Sorting

Search made it possible to locate specific products, but browsing a catalogue isn't always a search-driven activity. Customers often want to explore products by price or alphabetically without having a particular item in mind.

Introducing sorting provides another way of navigating the catalogue and allows the product listing to be reordered without changing the underlying search criteria.

### 4.1 Extending the Catalogue Interface

The search toolbar introduced earlier was extended to include a sorting control. Rather than presenting a standalone drop-down list, I chose to use a Bootstrap input group to combine a descriptive label with the available sort options.

```HTML
    <div class="col-md-3 mt-3 mt-md-0">
        <div class="d-flex flex-column flex-md-row align-items-md-center">
            <div class="input-group">
                <span class="input-group-text">Sort By</span>
                <select asp-for="SortBy"
                        class="form-select"
                        id="sort-by">
                    <option value="">Catalogue Order</option>
                    <option value="name">Name (A-Z)</option>
                    <option value="name-desc">Name (Z-A)</option>
                    <option value="price-asc">Price: Low to High</option>
                    <option value="price-desc">Price: High to Low</option>
                </select>
            </div>
        </div>
    </div>
```

Several iterations of the user interface were explored before settling on the final design. A standalone label resulted in awkward wrapping on smaller viewports, whilst using a placeholder option obscured the fact that the catalogue already had a default ordering. The input group approach provided a more compact and explicit representation of the current sort state.

A "Catalogue Order" option was also included to allow users to return to the original product ordering after applying a sort.

### 4.2 Capturing Sort Requests

Much like the search term, the selected sort option is captured by the Razor Page using a bound property and passed through to the catalogue service as part of the search request.

The page model incorporates the selected value when constructing the request object:

```csharp

var request = new ProductSearchRequest
{
    SearchTerm = SearchTerm,
    SortBy = SortBy ?? string.Empty
};

```

Using the existing request model meant that sorting could be introduced without changing the service interface. The catalogue service simply receives an additional piece of query metadata describing how the results should be ordered.

### 4.3 Applying Sort Criteria

With the selected sort option now flowing through to the catalogue service, the final step was to translate that value into the appropriate ordering expression:

```csharp
query = request.SortBy switch
{
    "price-asc" =>
        query.OrderBy(p => (double)p.Price),

    "price-desc" =>
        query.OrderByDescending(p => (double)p.Price),

    "name" =>
        query.OrderBy(p => p.Name),

    "name-desc" =>
        query.OrderByDescending(p => p.Name),

    _ =>
        query
};
```

A switch expression provides a concise way to map the selected sort option to the corresponding query behaviour whilst keeping the implementation easy to extend.

One unexpected issue emerged whilst implementing price sorting. The application uses SQLite during development and EF Core is unable to translate `OrderBy()` expressions that operate directly on decimal values. Attempting to order by `Price` resulted in a runtime exception:

```text
SQLite does not support expressions of type 'decimal'
in ORDER BY clauses.
```

Casting the value to `double` within the sort expression resolved the issue whilst still allowing the query to execute on the database server.

The underlying product model continues to store prices as decimal; the cast is only required to accommodate a limitation of the EF Core SQLite provider when translating sorting expressions.

Whilst SQLite has served the Storefront project well as a lightweight development database, this issue highlighted some of the compromises that can emerge as an application becomes more feature rich. It may make sense to switch local development to PostgreSQL in a future iteration, particularly as the application already targets PostgreSQL in production.

To further streamline the experience, the sorting control automatically submits the form when the selected option changes, avoiding the need for users to click the Search button after selecting a sort order:

```javascript
const sortBy = document.getElementById("sort-by");

    if (sortBy) {
        sortBy.addEventListener("change", () => {
            sortBy.form.submit();
        });
    }
```

---

## 5 Reviewing the Result

The product catalogue now provides two complementary ways of helping customers discover products. Search enables users to locate specific items by name or description, whilst sorting allows the catalogue to be browsed from different perspectives without changing the underlying search criteria.

Behind the scenes, the introduction of a dedicated catalogue service has also established a cleaner architectural foundation for future enhancements. Search and sorting criteria are now encapsulated within a request model, results are returned via a dedicated result model, and the Razor Page is no longer responsible for constructing database queries directly.

![Storefront search and sorting](../../assets/storefront-search-and-sorting.jpg)

Although relatively modest in scope, these changes significantly improve the usability of the catalogue and bring the Storefront application closer to a production ready e-commerce experience.

The service layer and query pipeline introduced in this article were intentionally designed with future expansion in mind. In the [next article](/blog/adding-product-filtering-to-aspnet-core-storefront),  we'll build on this foundation by introducing product filtering, allowing customers to narrow catalogue results by category, department, condition and colour.


