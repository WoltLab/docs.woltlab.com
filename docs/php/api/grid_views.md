# Grid Views

Grid views are a generic solution for the creation of listings that are ubiquitous in the software.
The layout is hard-coded and renders entries in the form of a table.
In addition to rendering, the grid view also takes care of sorting, filtering and pagination, and ensure that a lot of boilerplating becomes obsolete.

The implementation essentially offers the following advantages:
1. A uniform appearance and usability for the user.
2. An easy way for developers to create their own grid views.
3. An easy way for developers to extend existing grid views using plugins.

## Usage

### AbstractGridView

Grid views obtain their data from a database object list and display it using a defined column configuration.

Example:

```php
<?php

namespace wcf\system\gridView\admin;

use wcf\data\DatabaseObjectList;
use wcf\system\gridView\AbstractGridView;
use wcf\system\gridView\GridViewColumn;
use wcf\system\gridView\renderer\ObjectIdColumnRenderer;

/**
 * @extends AbstractGridView<Example, ExampleList>
 */
final class ExampleGridView extends AbstractGridView
{
    public function __construct()
    {
        $this->addColumns([
            GridViewColumn::for('id')
                ->label('wcf.global.objectID')
                ->renderer(new ObjectIdColumnRenderer())
                ->sortable(),
            GridViewColumn::for('title')
                ->label('wcf.global.title')
                ->sortable()
                ->titleColumn()
        ]);

        $this->setDefaultSortField('title');
    }

    #[\Override]
    public function isAccessible(): bool
    {
        return true;
    }

    #[\Override]
    protected function createObjectList(): DatabaseObjectList
    {
        return new ExampleDatabaseObjectList();
    }
}
```

Views that are used exclusively by the ACP should be [restricted to the ACP](rpc_api.md#restricting-views-to-the-acp).

### AbstractGridViewPage

A grid view can be displayed on a page by inheriting from `AbstractGridViewPage`.

Example:

```php
<?php

namespace wcf\acp\page;

use wcf\page\AbstractGridViewPage;

/**
 * @extends AbstractGridViewPage<ExampleGridView>
 */
final class ExampleListPage extends AbstractGridViewPage
{
    #[\Override]
    protected function createGridView(): AbstractGridView
    {
        return new ExampleGridView();
    }
}
```

```smarty
{include file='header'}

<div class="section">
	{unsafe:$gridView->render()}
</div>

{include file='footer'}
```

## Columns

Columns can be created using the `GridViewColumn::for` method. This expects a unique string as a parameter, which is equivalent to the corresponding key in the data source.

The `label` method can be used to give the column a human readable label.

Example:

```php
final class FooGridView extends AbstractGridView
{
    public function __construct()
    {
        $this->addColumns([
            GridViewColumn::for('id')
                ->label('wcf.global.objectID'),
            GridViewColumn::for('name')
                ->label('wcf.global.name'),
        ]);
    }
}
```

### Renderer

Renderers can be applied to columns to format the output. A column can have multiple renderers. The renderers are applied in the order in which they were set.

```php
GridViewColumn::for('foo')
    ->renderer([
        new FooColumnRenderer(),
        new BarColumnRenderer(),
    ])
```

#### CategoryColumnRenderer

`CategoryColumnRenderer` can be set to columns that contain the ID of categories. This results in the name of the category being output.

#### CurrencyColumnRenderer

`CurrencyColumnRenderer` formats the content of a column as a currency. Expects the content of the column to be a decimal.

Example:

```php
GridViewColumn::for('foo')
    ->renderer(new CurrencyColumnRenderer('EUR'))
```

#### DefaultColumnRenderer

The `DefaultColumnRenderer` is implicitly applied to all columns unless one ore more renderers have been explicitly set.

#### EmailColumnRenderer

`EmailColumnRenderer` formats the content of the column as an email address.

#### FilesizeColumnRenderer

`FilesizeColumnRenderer` formats the content of the column as a file size.

#### IpAddressColumnRenderer

`IpAddressColumnRenderer` outputs the value by attempting to interpret it as IPv4 if possible, otherwise shows the IPv6 address.

#### LinkColumnRenderer

`LinkColumnRenderer` allows the setting of a link to a column.

Example:

```php
GridViewColumn::for('foo')
    ->renderer(new LinkColumnRenderer(FooEditForm::class))
```

#### NumberColumnRenderer

`NumberColumnRenderer` formats the content of a column as a number using `StringUtil::formatNumeric()`.

#### ObjectIdColumnRenderer

`ObjectIdColumnRenderer` formats the content of a column as an object id.

#### PhraseColumnRenderer

`PhraseColumnRenderer` attempts to evaluate the value as a phrase and outputs it as plain text otherwise.

#### TimeColumnRenderer

`TimeColumnRenderer` renders a unix timestamp into a human readable format.

#### TruncatedTextColumnRenderer

`TruncatedTextColumnRenderer` truncates the content of a column to a length of 80 characters (default value).

#### UserColumnRenderer

`UserColumnRenderer` formats the content of a column as a user.

#### UserLinkColumnRenderer

`UserLinkColumnRenderer` is a combination of the `UserColumnRenderer` and the `LinkColumnRenderer`.

Example:

```php
GridViewColumn::for('foo')
    ->renderer(new UserLinkColumnRenderer(FooEditForm::class))
```

### Custom Renderer

If necessary, you can define your own renderers:

```php
GridViewColumn::for('id')
    ->renderer([
        new class extends DefaultColumnRenderer {
            public function render(mixed $value, DatabaseObject $row): string
            {
                return 'foo: ' . $value;
            }
        },
    ]),
```

### Row Link

A row link applies a link to every column in the grid.

```php
final class FooGridView extends AbstractGridView
{
    public function __construct()
    {
        $this->addRowLink(new GridViewRowLink(FooEditForm::class));
    }
}
```

The constructor supports 3 optional parameters:
1. `string $controllerClass`: The controller to which the link should refer.
2. `array $parameters`: Additional parameters for the controller.
3. `string $cssClass`: CSS class for the link.

### Sorting

Columns can be marked as sortable so that the user has the option of sorting according to the content of the column.

```php
GridViewColumn::for('foo')
    ->sortable()
```

By default, sorting is based on the `id` of the column.
Optionally, you can specify the name of an alternative database column to be used for sorting instead:

```php
GridViewColumn::for('foo')
    ->sortable(sortByDatabaseColumn: "table_alias.columnName")
```

Each column can declare its own default sort order via the `defaultSortOrder` argument (`ASC` or `DESC`).
When the user switches sorting to a different column, the column's default sort order is applied instead of always defaulting to `ASC`:

```php
GridViewColumn::for('time')
    ->sortable(defaultSortOrder: 'DESC')
```

The default sorting can be defined after the column configuration has been defined:

```php
final class FooGridView extends AbstractGridView
{
    public function __construct()
    {
        GridViewColumn::for('title')
            ->sortable();
        
        $this->setDefaultSortField('title');
        $this->setDefaultSortOrder('ASC');
    }
}
```

### Filtering

Filters can be defined for columns so that the user has the option to filter by the content of a column.
The method accepts a class string of a filter or an instantiated filter.

```php
GridViewColumn::for('id')
    ->filter(TextFilter::class);

GridViewColumn::for('id')
    ->filter(new TextFilter('id', 'label'));
```

A filter given as a class name receives the id and the label of the column.
The label of a filter is shown as text (see [List Views](list_views.md#filtering)), therefore markup and entities in the label of the column are shown literally in the filter dialog.

In addition, filters can be assigned directly to the grid view if, for example, filtering should be possible for data that is not displayed as a separate column.

```php
class ExampleGridView extends AbstractGridView
{
    public function __construct()
    {
        $this->addAvailableFilters([
            new TextFilter('title', 'wcf.global.title'),
        ]);
    }
}
```

Grid Views and List Views share the same filters.
A complete list of available filters can be found in the [List View documentation](list_views.md#filtering).

## Customization

### Number of Items

By default, grid views use a pagination that shows 20 rows per page. You can set a custom number of rows per page:

```php
class ExampleGridView extends AbstractGridView
{
    public function __construct()
    {
        $this->setRowsPerPage(50);
    }
}
```

### Column Visibility

Columns can be hidden by default using the `hidden` method.
If the grid view is column configurable, the user can select the visible columns through a dialog in the filter bar, which also allows to show the columns that are hidden by default.

```php
class ExampleGridView extends AbstractGridView
{
    public function __construct()
    {
        $this->addColumns([
            GridViewColumn::for('title')
                ->label('wcf.global.title')
                ->titleColumn(),
            GridViewColumn::for('time')
                ->label('wcf.global.date')
                ->renderer(new TimeColumnRenderer()),
            GridViewColumn::for('views')
                ->label('wcf.example.views')
                ->renderer(new NumberColumnRenderer())
                ->hidden(),
        ]);

        $this->setColumnConfigurable();
    }
}
```

The title column (see `titleColumn()`) is always visible and cannot be hidden by the user.
The selected columns are not persisted, but they are part of the URL of the page (`columns[]` parameter).
In grid views that are not column configurable, hidden columns are never shown.

### Primary Button

A primary button can be displayed in the filter bar of the grid view using the `ViewPrimaryButton` class.
It supports two modes: a link that navigates to a URL, or a button that triggers an action via a CSS class.

#### Link Button

```php
class ExampleGridView extends AbstractGridView
{
    public function __construct()
    {
        $this->setPrimaryButton(
            ViewPrimaryButton::forLink(
                'wcf.example.add',
                FontAwesomeIcon::fromValues('plus'),
                LinkHandler::getInstance()->getControllerLink(ExampleAddForm::class),
            )
        );
    }
}
```

#### Action Button

```php
class ExampleGridView extends AbstractGridView
{
    public function __construct()
    {
        $this->setPrimaryButton(
            ViewPrimaryButton::forButton(
                'wcf.example.add',
                FontAwesomeIcon::fromValues('plus'),
                'exampleAddButton',
            )
        );
    }
}
```

The same class is used for the [primary button of list views](list_views.md#primary-button).


### Additional Parameters

A grid view can be provided with additional parameters, e.g. to filter them by a specific category:

```php
class ExampleGridView extends AbstractGridView
{
    public function __construct(public readonly int $categoryID)
    {
        parent::__construct();
    }

    #[\Override]
    protected function createObjectList(): DatabaseObjectList
    {
        $list = new ExampleList();
        $list->getConditionBuilder()->add('categoryID = ?', [$this->categoryID]);

        return $list;
    }

    #[\Override]
    public function getParameters(): array
    {
        return ['categoryID' => $this->categoryID];
    }
}
```

```php
class ExampleListPage extends AbstractGridViewPage
{
    public int $categoryID = 0;

    #[\Override]
    public function readParameters()
    {
        parent::readParameters();
        
        if (isset($_REQUEST['categoryID'])) {
            $this->categoryID = \intval($_REQUEST['categoryID']);
        }
    }

    #[\Override]
    protected function createGridView(): AbstractGridView
    {
        return new ExampleGridView($this->categoryID);
    }

    #[\Override]
    protected function getBaseUrlParameters(): array
    {
        return [
            'categoryID' => $this->categoryID,
        ];
    }
}
```

## Events

Existing grid views can be modified using events.

Example of adding an additional column:

```php
$eventHandler->register(
    \wcf\event\gridView\admin\UserRankGridViewInitialized::class,
    static function (\wcf\event\gridView\admin\UserRankGridViewInitialized $event) {
         $event->gridView->addColumnBefore(
            GridViewColumn::for('hideTitle')
                ->label('hideTitle')
                ->renderer(new NumberColumnRenderer())
                ->sortable(),
            'requiredPoints'
        );
    }
);
```

## Interactions

Interaction providers can be specified using the methods `setInteractionProvider()` and `setBulkInteractionProvider()` (for bulk interactions). 

Example: 

```php
final class ExampleGridView extends AbstractGridView
{
    public function __construct()
    {
        ...

        $this->setInteractionProvider(new ExampleInteractions());
        $this->setBulkInteractionProvider(new ExampleBulkInteractions());
    }
}
```
