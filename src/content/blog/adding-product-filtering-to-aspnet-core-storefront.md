---
title: "Adding Product Filtering to an ASP.NET Core Storefront"
description: "Add category, department, condition and colour filters to an ASP.NET Core Razor Pages storefront, integrating product filtering with existing search and sorting."
pubDate: "Dec 18 2026"
heroImage: "../../assets/aspnet-core-storefront-product-filtering.jpg"
---

With search and sorting in place (see my [previous article](/blog/adding-search-and-sorting-to-an-aspnet-core-storefront)), I decided to add product filtering to make the growing catalogue easier to browse. 

I wanted customers to be able to narrow the product listing using attributes such as category, department, condition and colour, without losing the ability to search or change the sort order. 

What initially seemed like a straightforward addition of four dropdowns raised some interesting questions about the catalogue's metadata, the distinction between internal data models and customer-facing terminology, and how the interface should behave when several criteria were applied together. The result was a filtering feature that built on the existing catalogue service while keeping the browsing experience simple.

The code for this article is available in the GitHub repository linked from the site header.

## 1 Choosing the Filters

I initially settled on four filters: Category, Audience, Condition and Size. Category was already represented by a database table rather than an enum, reflecting its potentially more dynamic nature. As the catalogue grows, categories may need to be added or reorganised, whereas attributes such as audience and condition belong to relatively stable sets of predefined values represented by enums.

Size seemed an obvious choice for a clothing catalogue but it quickly became clear that the existing data was not structured to support it. Sizes were stored as free-form text, covering everything from S, M and L to different clothing and shoe sizing conventions. A simple dropdown would have been misleading, and I didn't want to introduce a more elaborate sizing model just to support this feature.

Colour was a better fit. Each product already had a descriptive colour, such as Faded Charcoal Black, as well as a normalised `BaseColour` value that could be used for filtering. That let me offer a manageable list of colours without trying to interpret every product description.

It did raise one awkward question: what about a striped or colour-blocked garment with several equally prominent colours? We looked through the catalogue names and descriptions for possible examples, but they weren't enough to establish which items genuinely lacked a dominant colour. I added `Multicolour` to the enum as an option for future products, while deliberately leaving the existing catalogue classifications untouched.

That gave me four useful filters based on data we could actually trust: Category, Audience, Condition and Colour. I could then concentrate on how customers would use them, rather than reshaping the catalogue to fit the interface.

---

## 2 Building the Filter Interface


I wanted filtering to be available without taking over the product listing. Search and sorting already occupied the catalogue toolbar, so I added a Filters button alongside them. On larger screens, the three controls line up with the product columns below; on smaller screens, they stack naturally.


### 2.1 Extending the Catalogue Toolbar


The new button needed to make the additional options discoverable without competing with the existing Search action. A plain grey outline initially looked too much like the disabled View Details buttons on sold-out products, while a solid bronze button was too prominent. I settled on a softly tinted beige background with a bronze border, keeping the stronger bronze treatment for primary actions.

Bootstrap Collapse provided a straightforward way to reveal the filter panel only when needed. The button's markup was deliberately simple:

```html
<button type="button"
        class="btn btn-bronze-outline w-100"
        data-bs-toggle="collapse"
        data-bs-target="#productFilters"
        aria-expanded="@(hasFilters ? "true" : "false")"
        aria-controls="productFilters">
    Filters
    <span class="filter-chevron ms-2" aria-hidden="true"></span>
</button>
```

The `data-bs-target` attribute links the button to the panel, while `aria-expanded` reflects whether any filters are already selected. I also added a small chevron to make the expanding behaviour clearer. The `hasFilters` expression was introduced when I refined the panel to remain open after applying filters. That behaviour is covered in Section 5.1.

---

### 2.2 Building the Filter Panel

The collapsible panel sits immediately below the toolbar, spanning the full width of the catalogue rather than being constrained to the Filters button's column. The panel uses a white card to keep the additional controls visually separate from the product listing without introducing another strong block of colour.


The structure is straightforward:

```html
<div class="collapse mt-3 @(hasFilters ? "show" : "")"
     id="productFilters">
    <div class="card">
        <div class="card-body">
            <div class="row g-3">
                <!-- Four filter dropdowns -->
            </div>
            <div class="d-flex flex-wrap gap-2 justify-content-end mt-4">
                <!-- Clear Filters and Apply Filters -->
            </div>
        </div>
    </div>
</div>
```
The conditional `show` class keeps the panel expanded when filters are active. This was a later refinement to the user experience, which I'll discuss in Section 5.

Each dropdown uses Bootstrap's responsive column classes, allowing the four controls to appear side by side on larger screens, in two columns on smaller screens and stacked on mobile. The Apply Filters button and Clear Filters link sit together beneath the dropdowns, allowing customers to adjust several criteria before submitting them.

At this stage, the important decision was the layout, rather than how the dropdowns obtained their values. The enum based options and database backed categories are covered in Section 3.1.

I also reconsidered the terminology used in the filter panel. The underlying model calls the field `Audience`, with values such as `Mens`, `Womens` and `Unisex`, but that label felt rather abstract for shoppers. I used Department in the interface while leaving the enum and its binding unchanged. It was a useful reminder that the terminology in the code doesn't always need to appear in front of customers.

![](../../assets/product-filters-panel.jpg)

---

## 3 Connecting the Filters to the Catalogue

With the filter panel in place, the next step was to populate the dropdowns and connect the selected values to the existing catalogue service. This involved extending the search request model and applying the additional criteria to the underlying product query.


### 3.1 Populating the Filter Dropdowns


The four dropdowns looked similar in the interface, but their values came from two different sources. Department, Condition and Colour were already defined as enums, so I could use Razor's `Html.GetEnumSelectList<T>()` helper rather than maintain separate option lists. For example, the Department control used the existing `Audience` enum:

```html
<label asp-for="Audience" class="form-label">Department</label>
<select asp-for="Audience"
        asp-items="Html.GetEnumSelectList<Audience>()"
        class="form-select">
    <option value="">All Departments</option>
</select>
```

The `asp-items` attribute supplies the available options, while `asp-for` binds the selected value to the Razor page model's `Audience` property. I kept the first option empty so that leaving Department at All Departments would not restrict the results. The same pattern worked for `ItemCondition` and `BaseColour`, including the newly supported `Multicolour` value.

Category needed a different approach because its values were stored in a database table. Rather than querying Entity Framework directly from the page, the existing `IProductCatalogueService` was extended with a category retrieval operation. The page model then converted the returned categories into the `SelectListItem` collection expected by the dropdown:

```csharp
var categories = await _catalogueService.GetCategoriesAsync();

CategoryOptions = categories
    .Select(c => new SelectListItem
    {
        Value = c.Id.ToString(),
        Text = c.Name
    })
    .ToList();
```

The corresponding Razor control used that collection instead of an enum:

```html
<label asp-for="CategoryId" class="form-label">Category</label>
<select asp-for="CategoryId"
        asp-items="Model.CategoryOptions"
        class="form-select">
    <option value="">All Categories</option>
</select>
```

This kept the catalogue service responsible for retrieving data and the page model responsible for preparing it for display. It also meant that the category list could reflect the catalogue data without maintaining a second list in code.

The dropdowns were now populated, but displaying the options was only part of the work. The selected values still needed to travel through the request model before the catalogue query could apply them.

### 3.2 Extending the Search Request

The catalogue service already accepted a `ProductSearchRequest` for search and sorting, so there was no need to change its method signature. Instead, the request was extended with the four optional filter values:

```csharp
public int? CategoryId { get; init; }
public Audience? Audience { get; init; }
public ItemCondition? Condition { get; init; }
public BaseColour? BaseColour { get; init; }
```

Making the properties nullable was important. An empty dropdown selection should mean no restriction, rather than selecting the first enum value by default. Category continued to use an integer ID from the database; the other three properties used their existing enum types.


The Razor page model also needed to capture the selections from the GET query string. I added corresponding properties with `[BindProperty(SupportsGet = true)]`, following the pattern already used for the search term and sort order. Once bound, the values were copied into the request passed to the catalogue service:

```csharp
var request = new ProductSearchRequest
{
    SearchTerm = SearchTerm,
    SortBy = SortBy ?? "name",
    CategoryId = CategoryId,
    Audience = Audience,
    Condition = Condition,
    BaseColour = BaseColour
};

Catalogue = await _catalogueService.SearchAsync(request);
```

That kept the page model's role deliberately small: collect the user's criteria, construct the request and hand it to `SearchAsync()`. The dropdown values were now reaching the service, but the query still needed to use them to narrow the results.

### 3.3 Applying the Filters

With the selected values reaching the catalogue service, the final step was to incorporate them into the existing product query. Rather than introducing separate queries for different combinations of filters, `SearchAsync()` was extended with a series of conditional `Where` clauses.

Each filter is applied only when its corresponding request property has a value:

```csharp
if (request.CategoryId.HasValue)
{
    query = query.Where(p =>
        p.CategoryId == request.CategoryId.Value);
}

if (request.Audience.HasValue)
{
    query = query.Where(p =>
        p.Audience == request.Audience.Value);
}

if (request.Condition.HasValue)
{
    query = query.Where(p =>
        p.Condition == request.Condition.Value);
}

if (request.BaseColour.HasValue)
{
    query = query.Where(p =>
        p.BaseColour == request.BaseColour.Value);
}
```

The nullable properties introduced in the previous subsection made this straightforward. When a filter was left unselected, its condition was simply skipped, leaving the query unrestricted by that attribute.

Because each condition builds on the same `IQueryable`, multiple selections can be combined without any additional logic. For example, selecting Outerwear, Womens and Excellent narrows the results to products matching all three criteria.

The filters were applied before sorting and projecting the results into `ProductCardViewModel` instances. This allowed the existing catalogue query to retain responsibility for retrieving and presenting matching products, without introducing a separate filtering mechanism.

Importantly, the implementation remained within the existing catalogue service. The Razor page model continued to coordinate the request, while `SearchAsync()` handled the query logic.

---

## 4 Combining Filtering with Search and Sorting

With the individual filters working, the next consideration was how they would interact with the existing search and sorting functionality. Customers needed to be able to refine a search using several filters without losing their search term or selected sort order.

Fortunately, the catalogue service already handled these operations through a single `ProductSearchRequest`. Filtering could therefore be incorporated into the existing query rather than introducing a separate workflow.

The filter controls were placed within the same GET form as the search and sorting controls, allowing all the selected values to be submitted together. Changing the sort order also submits the form automatically, preserving the current search term and filter selections. For example, a customer could search for "jacket", select Outerwear and Excellent, and sort the matching products by price.

Because the criteria are passed through the query string, the resulting URL retains the complete selection. This also means that filtered catalogue views can be bookmarked or shared without losing the selected criteria.

Within `SearchAsync()`, the search term and selected filters progressively narrow the underlying query. Sorting is then applied to the matching products, ensuring that the chosen order reflects the filtered results rather than the entire catalogue.

The existing `ProductSearchResult` also provided the total number of matching products, making it possible to give customers feedback about their selections. When no products matched the combined criteria, the catalogue displayed an appropriate message rather than leaving an unexplained empty product grid.

The important outcome was that search, filtering and sorting continued to operate as parts of the same catalogue query. No separate filtering service or additional page was required, and the existing architecture remained straightforward to extend.

---

## 5 Refining the User Experience

With filtering working alongside search and sorting, a few smaller usability issues became apparent. Although the underlying query behaved correctly, the interface also needed to make it clear which filters were active and provide a straightforward way to remove them.

### 5.1 Preserving Filter State

The first issue involved the collapsible filter panel. Initially, applying filters refreshed the catalogue but returned the panel to its collapsed state. Although the selected values were retained, customers had to reopen the panel to see or adjust their selections.

I wanted the panel to remain expanded whenever one or more filters were active, while staying collapsed when the catalogue was unfiltered.

A simple Razor expression was sufficient to determine whether any filters were selected:

```csharp
bool hasFilters =
    Model.CategoryId.HasValue ||
    Model.Audience.HasValue ||
    Model.Condition.HasValue ||
    Model.BaseColour.HasValue;
```

The resulting value was used to control both the panel's Bootstrap `show` class and the Filters button's `aria-expanded` attribute:

```html
<div class="collapse mt-3 @(hasFilters ? "show" : "")"
     id="productFilters">
```

This keeps the panel expanded after applying filters, making the selected criteria immediately visible. When no filters are active, the panel returns to its collapsed state.

The dropdowns also retain their selected values through Razor's `asp-for` binding, ensuring that the interface reflects the criteria used to retrieve the products.

### 5.2 Clearing Filters

The second refinement was providing a convenient way to remove all active filters without also clearing the search term or resetting the sort order.

Rather than introducing additional JavaScript or a separate page handler, the Clear Filters control was implemented as a link back to the Products page:

```html
<a asp-page="/Products"
   asp-route-SearchTerm="@Model.SearchTerm"
   asp-route-SortBy="@Model.SortBy"
   class="btn btn-outline-secondary">
    Clear Filters
</a>
```

The Razor Anchor Tag Helper generates a URL containing the current search term and sort order, but deliberately omits the four filter parameters.

As a result, selecting Clear Filters reloads the catalogue without category, department, condition or colour restrictions, while preserving any active search and sorting preferences.

Because `hasFilters` becomes `false`, the filter panel also returns to its collapsed state automatically.

These refinements required relatively little additional code, but made the filtering experience more predictable. Customers can see which criteria are active, adjust them without losing their selections, and return to a broader product listing without starting their search again.

---

What started as a relatively simple addition to the catalogue turned out to involve more thought about the underlying product metadata and the browsing experience than the filtering logic itself. By building on the existing catalogue service, the implementation remained straightforward, while the smaller interface refinements helped make the feature feel more complete. There are still areas to revisit, particularly structured size filtering and automated tests, but the catalogue now offers a more flexible way to explore the available products.

In the next article, I'll build on these improvements by introducing pagination, allowing customers to navigate the growing catalogue without loading every matching product onto a single page.



















