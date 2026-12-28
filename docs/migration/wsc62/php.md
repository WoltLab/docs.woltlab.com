# Migrating from WoltLab Suite 6.2 - PHP

## Category List Pages

The legacy category list pages based on `AbstractCategoryListPage` have been replaced by [Node Tree Views](../../php/api/node_tree_views.md).
The new implementation renders the categories using `CategoryNodeTreeView` and integrates with the [Interactions](../../php/api/interactions.md) system, which provides drag and drop sorting, an interaction context menu and inline quick interactions out of the box.

To migrate an existing category list page to the new infrastructure, the following steps are required.

### Extend `AbstractCategoryNodeTreeViewPage`

Change the parent class of the list page from `AbstractCategoryListPage` to `AbstractCategoryNodeTreeViewPage` and update the type declaration of `$objectTypeName` from untyped to `string`:

```php
class ArticleCategoryListPage extends AbstractCategoryNodeTreeViewPage
{
    public $activeMenuItem = 'wcf.acp.menu.link.article.category.list';

    public string $objectTypeName = 'com.woltlab.wcf.article.category';
}
```

The previously used template, action handlers and read methods are no longer required and can be removed.
`AbstractCategoryNodeTreeViewPage` uses the `categoryNodeTreeView` template and creates the matching `CategoryNodeTreeView` instance automatically.

### Implement `getEditControllerClass()` and `getAddControllerClass()`

Two new methods have been added to `ICategoryType`:

- `getEditControllerClass(): string` returns the class name of the controller used to edit categories of this type.
- `getAddControllerClass(): string` returns the class name of the controller used to add categories of this type.

Both methods must be implemented by every concrete category type so that the node tree view and the interactions can link to the correct edit and add forms.

```php
class ArticleCategoryType extends AbstractCategoryType
{
    #[\Override]
    public function getEditControllerClass(): string
    {
        return ArticleCategoryEditForm::class;
    }

    #[\Override]
    public function getAddControllerClass(): string
    {
        return ArticleCategoryAddForm::class;
    }
}
```

`AbstractCategoryType` provides empty default implementations to avoid breaking existing third-party category types. Categories of types that do not provide these methods will not be editable through the node tree view.

### Pre-Selecting the Parent Category in the Add Form

`CategoryAddFormBuilderForm` now reads the optional `parentCategoryID` GET parameter and pre-selects the corresponding parent category in the add form.
This is used by the "Add Child Category" interaction in the node tree view to allow users to directly create a child category for a given node.

Custom subclasses of `CategoryAddFormBuilderForm` do not require any changes for this to work.

### Implement `getAffectedObjects()`

Deleting a category can also delete the objects assigned to it.
The new method `ICategoryType::getAffectedObjects(): array` returns the names of these objects, which are
then listed in the [confirmation prompt](../../php/api/interactions.md#associated-objects) of the delete
interaction.
The names are expected to be already localized.

```php
class ArticleCategoryType extends AbstractCategoryType
{
    #[\Override]
    public function getAffectedObjects(): array
    {
        return [WCF::getLanguage()->get('wcf.article.articles')];
    }
}
```

`AbstractCategoryType` provides a default implementation that returns an empty array, therefore existing
third-party category types do not require any changes.
Child categories should not be listed, because they are moved to the parent category instead of being deleted.

## ACP Search Providers

The registration of ACP search providers has been overhauled ([WoltLab/WCF#6681](https://github.com/WoltLab/WCF/issues/6681)).

### Registering Providers Through an Event

Providers are now registered through the PSR-14 event `wcf\event\acp\search\provider\ProviderCollecting`.
See the [ACP search providers](../../package/acp-search-providers.md) page for the full API reference.
The `acpSearchProvider` package installation plugin and the underlying database object remain available but are deprecated and should no longer be used for new providers.

A bootstrap script registers an event listener that adds the provider instances:

```php
EventHandler::getInstance()->register(
    \wcf\event\acp\search\provider\ProviderCollecting::class,
    static function (\wcf\event\acp\search\provider\ProviderCollecting $event) {
        $event->register(
            'com.example.myProvider',
            new \example\system\search\acp\MyAcpSearchResultProvider()
        );
    }
);
```

The provider class must still implement `wcf\system\search\acp\IACPSearchResultProvider`.
The first argument of `register()` is the textual identifier that is also used as the language item key for the result group title (`wcf.acp.search.provider.{providerName}`).

Providers are sorted by their translated label; the explicit `showOrder` from the deprecated PIP is no longer evaluated for event-registered providers.

Providers that are still registered through the deprecated `acpSearchProvider` PIP continue to work and are merged with the event-registered providers, but they are shadowed by event-registered providers using the same `providerName`.

### Searching Through the RPC API

The legacy AJAX action `wcf\data\acp\search\provider\ACPSearchProviderAction::getSearchResultList()` has been replaced by the RPC endpoint `GET /core/acp/search`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | `non-empty-string` | The search query. |
| `provider` | `string` (optional) | Restrict the search to a single provider identified by its `providerName`. |

The response payload has the following shape:

```json
{
    "results": [
        {
            "title": "Translated provider title",
            "items": [
                { "title": "…", "link": "…", "subtitle": "…" }
            ]
        }
    ]
}
```

The endpoint requires the `admin.general.canUseAcp` permission.
Each registered provider remains responsible for enforcing its own admin permissions inside `IACPSearchResultProvider::search()`.

## Search Results

The results of the full-text search are now rendered through the list view `wcf\system\listView\user\SearchResultListView`, which also takes care of the pagination.

### Custom Result Templates

Templates returned by `ISearchProvider::getResultListTemplateName()` are now rendered inside the list view.
The surrounding `<div class="section">` is provided by the search page and must be removed from the template.

Previously:

```smarty
<div class="section fooSearchResultList__container">
	<ul class="fooSearchResultList">
		{foreach from=$objects item='foo'}
			…
		{/foreach}
	</ul>
</div>
```

Now:

```smarty
<ul class="fooSearchResultList">
	{foreach from=$objects item='foo'}
		…
	{/foreach}
</ul>
```

Additional CSS classes for the surrounding container can be set by returning a list view from `ISearchProvider::getResultListView()` and calling `setContainerCssClassName()` on it.
See the [search](../../php/api/search.md#custom-list-view) page for details.

### New Method `ISearchProvider::getResultListView()`

The method `getResultListView(Search $search): ?AbstractListView` has been added to `wcf\system\search\ISearchProvider`.
Search providers extending `wcf\system\search\AbstractSearchProvider` inherit a default implementation that returns `null`.
Search providers that implement the interface directly must add this method.

## PSR-7 Responses in Pages and Forms

Since WoltLab Suite 5.5 a page or form could abort request processing in two different ways: by returning a PSR-7 `ResponseInterface` from one of its lifecycle methods, or by emitting the response manually using `HeaderUtil::redirect()` followed by `exit`.
Both approaches are problematic.
Returning a response forces every intermediate override to forward the return value of its parent call, and a manually emitted redirect bypasses the PSR-15 middleware pipeline entirely, causing it to miss the cache-control headers that are applied to every regular response.

WoltLab Suite 6.3 therefore standardizes on `setPsr7Response()`, which exists since WoltLab Suite 5.5, as the only supported way to define the response of a page or a form.

### Changed Return Types

The following methods are now declared as `@return void` and no longer accept a `ResponseInterface` as their return value:

| Interface | Methods |
|-----------|---------|
| `wcf\page\IPage` | `readParameters()`, `readData()`, `show()` |
| `wcf\form\IForm` | `readFormParameters()`, `validate()`, `save()` |

`IPage::__run()` is not affected and continues to be declared as `@return void|ResponseInterface`.

Returning a response from one of the methods listed above keeps working at runtime, because `AbstractPage::__run()` and `AbstractForm::submit()` still pass the return value through `maybeSetPsr7Response()`.
The behavior is retained for backwards compatibility only and should not be relied upon for new code; static analysis will report the return value as unused.

### Migrating a Returned Response

Previously:

```php
#[\Override]
public function readParameters()
{
    parent::readParameters();

    if ($this->shouldRedirect()) {
        return new RedirectResponse(
            LinkHandler::getInstance()->getControllerLink(ExampleListPage::class)
        );
    }

    // …
}
```

Now:

```php
#[\Override]
public function readParameters()
{
    parent::readParameters();

    if ($this->shouldRedirect()) {
        $this->setPsr7Response(new RedirectResponse(
            LinkHandler::getInstance()->getControllerLink(ExampleListPage::class),
            303
        ));

        return;
    }

    // …
}
```

`setPsr7Response()` only stores the response, it does not abort the current method.
The explicit `return` is required whenever the call is not the last statement of the method.

Redirects that follow a successful form submission should use the status code 303 (See Other) instead of relying on the default of 302, so that the browser performs the follow-up request using `GET`.

### Migrating `HeaderUtil::redirect()`

Redirects that were emitted manually are migrated the same way:

```php
// previously
HeaderUtil::redirect(LinkHandler::getInstance()->getControllerLink(ExampleListPage::class));

exit;

// now
$this->setPsr7Response(new RedirectResponse(
    LinkHandler::getInstance()->getControllerLink(ExampleListPage::class),
    303
));

return;
```

Take care when replacing an `exit`: it terminated the whole request, whereas the `return` only leaves the current method.
Every caller up the chain must be able to cope with the aborted method and must not continue as if the method had completed successfully.
Use the `hasPsr7Response()` method to guard the remaining logic:

```php
#[\Override]
public function readParameters()
{
    parent::readParameters();

    $this->readObjectType();
    if ($this->hasPsr7Response()) {
        return;
    }

    $this->readObjectList();
}
```

### `AbstractForm::readData()`

`AbstractForm::readData()` now aborts after `submit()` if a response was set, meaning that `AbstractPage::readData()` is no longer called in that case:

```php
#[\Override]
public function readData()
{
    if ($_POST !== [] || $_FILES !== []) {
        $this->submit();
        if ($this->hasPsr7Response()) {
            return;
        }
    }

    parent::readData();
}
```

Forms that set a response inside `save()` and override `readData()` must add the same guard, because the code following the `parent::readData()` call was previously unreachable due to the `exit` in `save()`:

```php
#[\Override]
public function readData()
{
    parent::readData();

    if ($this->hasPsr7Response()) {
        return;
    }

    $this->readOptionTree();
}
```

As a consequence of the early return, the `readData` event is no longer fired if a response was set during the submission of the form.
Event listeners that relied on being called in this situation must be moved to the `saved` event.

## Access Checks for Views

[Grid views](../../php/api/grid_views.md) and [list views](../../php/api/list_views.md) are exposed through RPC endpoints that instantiate the view by its class name.
The only protection against unauthorized access is `isAccessible()`, whose default implementation grants access to everybody.
Views that did not override this method were therefore accessible to any user, regardless of the permissions of the page they were embedded in.

`isAccessible()` must now be implemented by every view:

```php
final class ExampleGridView extends AbstractGridView
{
    #[\Override]
    public function isAccessible(): bool
    {
        return WCF::getSession()->hasPermission('admin.example.canManageExample');
    }
}
```

The returned value should match the requirements of the page that renders the view, including the checks for the required modules.

`AbstractGridView::isAccessible()` and `AbstractListView::isAccessible()` are deprecated and will become abstract with WoltLab Suite 6.4.
Until then they keep returning `true`, but throw a `BadMethodCallException` if both the debug mode and the developer tools are enabled, in order to surface views that have not been updated yet.

!!! warning "Do not call `parent::isAccessible()` when the parent class does not implement it itself, the deprecated default implementation throws in debug mode. Views that extend another concrete view, for example `ArticleListView`, may continue to delegate to their parent."

## ACP Authentication for RPC Endpoints and Views

RPC endpoints that replaced actions of the ACP only checked the permissions of the user, but not the reauthentication that is required to access the ACP ([WoltLab/WCF#6810](https://github.com/WoltLab/WCF/issues/6810)).
The endpoints and views that are used exclusively by the ACP now use the new attribute `wcf\system\endpoint\RequiresAcpAuthentication`.
This includes the grid views and node tree views in the `admin` namespaces of WoltLab Suite Core and its apps.

Existing endpoints and views of third-party packages continue to work without any changes, because the attribute is opt-in.
It is strongly recommended to add it to all endpoints and views that are used exclusively by the ACP, see [Restricting Endpoints to the ACP](../../php/api/rpc_api.md#restricting-endpoints-to-the-acp).
Previous versions of WoltLab Suite ignore the attribute, it can be added to packages that support WoltLab Suite 6.2 too.

Packages are affected if they call one of the restricted endpoints from the frontend, for example `DELETE /core/users/{id}` or `POST /core/cronjobs/{id}/execute`.
These requests are now rejected with the error code `permission_denied` if the user has no access to the ACP, or `acp_reauthentication_required` if they are not authenticated for the ACP.
Provide your own endpoint with the appropriate permission checks if the functionality is required in the frontend.

Endpoints that are used by both the frontend and the ACP are not restricted, for example those for articles, media and enabling, disabling or unbanning users.

### Rejected Requests in Interactions

Toggles, bulk interactions, `WoltLabSuite/Core/Component/ChangeShowOrder` and `WoltLabSuite/Core/Component/NodeTreeView` previously ignored rejected requests and appeared to be successful.
They now report the error, toggles additionally return to their previous state.
Bulk interactions stop and report the error only if the ACP authentication has expired.
Any other error is still not reported, but the entry of the affected object is no longer removed.

## Auto-Discovery of RPC Endpoints

[RPC endpoints](../../php/api/rpc_api.md) are now discovered automatically ([WoltLab/WCF#6608](https://github.com/WoltLab/WCF/pull/6608)).
Every class in `lib/system/endpoint/controller/` of the Core that uses the matching namespace `wcf\system\endpoint\controller\…` and implements `wcf\system\endpoint\IController` is registered without any further action.
See the [auto-discovery of endpoints](../../php/api/rpc_api.md#auto-discovery-of-endpoints) for the full list of requirements.

The `wcf\event\endpoint\ControllerCollecting` event is deprecated.
Event listeners that only register endpoints at this location can be removed from the bootstrap script:

```php
// This is no longer required.
EventHandler::getInstance()->register(
    \wcf\event\endpoint\ControllerCollecting::class,
    static function (\wcf\event\endpoint\ControllerCollecting $event) {
        $event->register(new \wcf\system\endpoint\controller\foo\bars\DeleteBar());
    }
);
```

Endpoints that are still registered through the event continue to work.

## Sitemaps

The registration of sitemap objects has been overhauled.

### Registering Sitemap Objects Through an Event

Sitemap objects are now registered through the PSR-14 event `wcf\event\sitemap\SitemapObjectCollecting`.
See the [sitemaps](../../php/api/sitemaps.md) page for the full API reference.
The object type definition `com.woltlab.wcf.sitemap.object` remains available but is deprecated and should no longer be used for new sitemap objects.

A bootstrap script registers an event listener that adds the sitemap objects:

```php
EventHandler::getInstance()->register(
    \wcf\event\sitemap\SitemapObjectCollecting::class,
    static function (\wcf\event\sitemap\SitemapObjectCollecting $event) {
        $event->register(new \wcf\system\sitemap\object\RegisteredSitemapObject(
            'com.example.plugin.sitemap.object.foo',
            new \example\system\sitemap\object\FooSitemapObject(),
            rebuildTime: 259200,
            packageID: $packageID,
        ));
    }
);
```

The processor class must still implement `wcf\system\sitemap\object\ISitemapObjectObjectType`.
The first argument of the `RegisteredSitemapObject` constructor is the name of the sitemap object that was previously the name of the object type.
It is used as the file name of the generated sitemap, as the key of the settings made by the administrator and as the suffix of the language item `wcf.acp.sitemap.objectType.{objectName}`.
Keeping the previous object type name therefore preserves the settings of existing installations.

Sitemap objects that are still registered through the deprecated object type definition continue to work and are merged with the objects registered through the event, but they are shadowed by an object registered through the event using the same name.

### Sitemap List in the ACP

`wcf\acp\page\SitemapListPage` has been converted into a grid view page and now renders `wcf\system\gridView\admin\SitemapGridView`.
The template events `headColumns`, `columns` and `contentFooterNavigation` of the template `sitemapList` have been removed.
Additional columns are added through the PSR-14 event `wcf\event\gridView\admin\SitemapGridViewInitialized` instead.

## Pruning the Trash

The apps no longer ship their own cronjob and option to permanently delete content from the trash.
The option `message_empty_recycle_bin_cycle` defines the number of days after which trashed content is deleted for all apps, `0` disables the pruning.
The cronjob `wcf\system\cronjob\EmptyRecycleBinCronjob` runs once per hour and calls the pruners that are registered through the PSR-14 event `wcf\event\moderation\TrashedContentPrunersCollecting`.

### Registering a Pruner

A bootstrap script registers an event listener that adds the pruners:

```php
EventHandler::getInstance()->register(
    \wcf\event\moderation\TrashedContentPrunersCollecting::class,
    static function (\wcf\event\moderation\TrashedContentPrunersCollecting $event) {
        $event->register(new \example\system\moderation\FooTrashedContentPruner());
    }
);
```

A pruner implements `wcf\system\moderation\ITrashedContentPruner` and permanently deletes up to `$limit` objects that have been moved to the trash before `$deletedBefore`:

```php
final class FooTrashedContentPruner implements ITrashedContentPruner
{
    #[\Override]
    public function prune(int $deletedBefore, int $limit): void
    {
        $fooList = new FooList();
        $fooList->getConditionBuilder()->add('isDeleted = ?', [1]);
        $fooList->getConditionBuilder()->add('deleteTime < ?', [$deletedBefore]);
        $fooList->sqlLimit = $limit;
        $fooList->readObjects();

        foreach ($fooList as $foo) {
            new DeleteFoo($foo)();
        }
    }
}
```

The content must store the time at which it was moved to the trash, usually in a `deleteTime` column that is set when the content is trashed and reset when it is restored.
Delete the objects through the same command that is used to delete them manually, so that the associated data is removed and the events are fired.
Each pruner only deletes a limited number of objects per execution of the cronjob, the remaining objects are deleted during the following executions.

## Recent Activity Events of Guests

Recent activity events now support content created by guests.
The `userID` column of `wcf1_user_activity_event` is nullable and the new `username` column stores the name of the guest.

A user id of `null` passed to `UserActivityEventHandler::fireEvent()` now denotes a guest and requires the guest's name to be passed as `username`.
Pass the guest's name instead of skipping guests:

```php
// Previously
if ($foo->userID !== null) {
    UserActivityEventHandler::getInstance()->fireEvent(
        'foo.bar.recentActivityEvent',
        $foo->fooID,
        null,
        $foo->userID,
        $foo->time
    );
}

// Since 6.3
UserActivityEventHandler::getInstance()->fireEvent(
    'foo.bar.recentActivityEvent',
    $foo->fooID,
    null,
    $foo->userID,
    $foo->time,
    username: $foo->username
);
```

`UserActivityEventHandler::fireEvents()` accepts an optional `username` key for each event.

There is no longer a fallback to the active user.
Previously, omitting the user id or passing `null` attributed the event to the active user.
`fireEvent()` and `fireEvents()` now throw a `\BadMethodCallException` if neither a user id nor a username is given, and `removeEvent()` no longer defaults to the active user.
Always pass the user id explicitly, for example `WCF::getUser()->userID` if the event is triggered by the active user.

Custom queries on `wcf1_user_activity_event` must take `NULL` values into account.
A condition like `userID NOT IN (?)` excludes all events of guests and must be written as `(userID IS NULL OR userID NOT IN (?))`.

Implementations of `IUserActivityEvent` that require a registered user, for example to look up the author of a comment, must handle guests.
The `TCommentResponseUserActivityEvent` trait provides `getCommentAuthor()` that returns a guest profile for comments written by guests.

## User Merging

The ACP form `wcf\acp\form\UserMergeForm` has been replaced by a dialog of the bulk interactions in the user list, the users are merged by the command `wcf\command\user\MergeUsers`.
`UserMergeForm` and `wcf\system\event\listener\AbstractUserMergeListener` are deprecated.
Event listeners for the `save` event of `UserMergeForm` are still executed, but should be migrated.

The PSR-14 event `wcf\event\user\UsersMerging` is fired before the merged users are deleted.
Instead of extending `AbstractUserMergeListener`, a bootstrap script registers the database columns that reference users through `UsersMerging::reassignUserColumn()`.
Unlike `AbstractUserMergeListener`, the column containing the username is not updated unless it is explicitly passed as `usernameColumn`.

```php
// Previously
class FooUserMergeListener extends AbstractUserMergeListener
{
    protected $databaseTables = [
        'foo1_foo',
        [
            'name' => 'foo1_foo',
            'userID' => 'editorID',
            'username' => 'editor',
        ],
        [
            'name' => 'foo1_bar',
            'username' => null,
            'ignore' => true,
        ],
    ];
}

// Since 6.3
EventHandler::getInstance()->register(
    \wcf\event\user\UsersMerging::class,
    static function (\wcf\event\user\UsersMerging $event) {
        $event->reassignUserColumn('foo1_foo', usernameColumn: 'username');
        $event->reassignUserColumn('foo1_foo', 'editorID', 'editor');
        $event->reassignUserColumn('foo1_bar', ignore: true);
    }
);
```

The registered columns are updated after all event listeners have been executed.
Listeners that need to perform other changes can access the destination user and the merged users through the properties `destinationUser` and `mergedUsers` of the event.

## User Renaming

Users are renamed through the command `wcf\command\user\UpdateUser`, which fires the PSR-14 event `wcf\event\user\UserRenamed`.
`wcf\system\event\listener\AbstractUserActionRenameListener` is deprecated.
Event listeners for the `rename` event of `wcf\data\user\UserAction` are still executed, but should be migrated.

Instead of extending `AbstractUserActionRenameListener`, a bootstrap script registers the database columns containing the username through `UserRenamed::updateUsernameColumn()`.

```php
// Previously
class FooUserActionRenameListener extends AbstractUserActionRenameListener
{
    protected $databaseTables = [
        'foo1_foo',
        [
            'name' => 'foo1_foo',
            'userID' => 'editorID',
            'username' => 'editor',
        ],
    ];
}

// Since 6.3
EventHandler::getInstance()->register(
    \wcf\event\user\UserRenamed::class,
    static function (\wcf\event\user\UserRenamed $event) {
        $event->updateUsernameColumn('foo1_foo');
        $event->updateUsernameColumn('foo1_foo', 'editorID', 'editor');
    }
);
```

The registered columns are updated after all event listeners have been executed.
Listeners that need to perform other changes can access the renamed user and the previous username through the properties `user` and `oldUsername` of the event.

## Creating and Updating Users

`wcf\data\user\UserAction` and `wcf\data\user\UserEditor` are deprecated, users are created and modified through the [database object builder](../../php/database-object-builder.md) `wcf\data\user\UserBuilder` and the commands in the `wcf\command\user` namespace.
The commands take care of all side effects, such as updating the user rank, the user online marking and the automatic user group assignments.

```php
// Previously
$action = new UserAction([], 'create', [
    'data' => [
        'username' => 'Foo',
        'email' => 'foo@example.com',
        'password' => $password,
    ],
    'groups' => [$groupID],
    'options' => [
        User::getUserOptionID('location') => 'Berlin',
    ],
]);
$user = $action->executeAction()['returnValues'];

// Since 6.3
$user = (new CreateUser(
    UserBuilder::forCreate()
        ->setUsername('Foo')
        ->setEmail('foo@example.com')
        ->setPassword($password)
        ->setRegistrationDate(\TIME_NOW)
        ->setGroupIDs([
            ...UserGroup::getGroupIDsByType([UserGroup::EVERYONE, UserGroup::USERS]),
            $groupID,
        ])
        ->setUserOption(User::getUserOptionID('location'), 'Berlin')
))();
```

```php
// Previously
$action = new UserAction([$user], 'update', [
    'data' => [
        'userTitle' => 'Bar',
        'fooColumn' => 1,
    ],
]);
$action->executeAction();

// Since 6.3
$user = (new UpdateUser(
    UserBuilder::forUpdate($user)
        ->setUserTitle('Bar')
        ->setCustomProperty('fooColumn', 1)
))();
```

The user options, the user groups and the content languages are stored in separate tables that are written after the user itself.
The object returned by `UserBuilder::create()` and `UserBuilder::update()` is therefore loaded before these tables have been written, always use the `CreateUser` and `UpdateUser` commands which return an up-to-date object.
`UserBuilder::delete()` only removes the database row, use the `DeleteUser` command to delete a user including the associated data.

The methods of `UserAction` and `UserProfileAction` have been replaced as follows:

| Method | Replacement |
| ------ | ----------- |
| `UserAction::create()` | `wcf\command\user\CreateUser` |
| `UserAction::update()` | `wcf\command\user\UpdateUser` |
| `UserAction::delete()` | `wcf\command\user\DeleteUser` |
| `UserAction::addToGroups()` | `wcf\command\user\AddUserToGroups` |
| `UserAction::removeFromGroups()` | `wcf\command\user\RemoveUserFromGroups` |
| `UserAction::ban()` / `unban()` | `wcf\command\user\BanUser` / `UnbanUser` |
| `UserAction::enable()` / `disable()` | `wcf\command\user\EnableUser` / `DisableUser` |
| `UserAction::confirmEmail()` / `unconfirmEmail()` | `wcf\command\user\ConfirmUserEmail` / `UnconfirmUserEmail` |
| `UserAction::enableAvatar()` / `disableAvatar()` | `wcf\command\user\EnableUserAvatar` / `DisableUserAvatar` |
| `UserAction::enableCoverPhoto()` / `disableCoverPhoto()` | `wcf\command\user\EnableUserCoverPhoto` / `DisableUserCoverPhoto` |
| `UserAction::enableSignature()` / `disableSignature()` | `wcf\command\user\EnableUserSignature` / `DisableUserSignature` |
| `UserAction::resendActivationMail()` | `wcf\command\user\ResendActivationMail` |
| `UserAction::saveUserConsent()` | RPC endpoint `wcf\system\endpoint\controller\core\users\SaveUserConsent` |
| `UserAction::devtoolsSetLanguage()` | RPC endpoint `wcf\system\endpoint\controller\core\devtools\SetLanguage` |
| `UserProfileAction::getMessagePreview()` | RPC endpoint `wcf\system\endpoint\controller\core\users\RenderSignaturePreview` |
| `UserProfileAction::getDetailedActivityPointList()` | RPC endpoint `wcf\system\endpoint\controller\core\users\GetUserActivityPointList` |
| `UserProfileAction::updateUserRank()` | `wcf\command\user\RefreshUserRanks` |
| `UserProfileAction::updateUserOnlineMarking()` | `wcf\command\user\RefreshUserOnlineMarkings` |
| `UserProfileAction::updateSpecialTrophies()` | `wcf\command\user\SetSpecialTrophies` |
| `SendNewPasswordWorker` | `wcf\command\user\SendNewPassword` |

Additionally, the commands `DisableUserMultifactor`, `DisconnectThirdPartyLogin` and `MergeUsers` have been added.

!!! warning "WoltLab Suite no longer uses `UserAction` to create, update or delete users. Event listeners for the `initializeAction` and `finalizeAction` events of `UserAction` are no longer executed for these operations and must be migrated to the PSR-14 events below. Conversely, the deprecated methods `UserAction::create()`, `UserAction::update()` and `UserAction::delete()` do not fire the new events."

### Events

The commands fire the following PSR-14 events:

| Event | Description |
| ----- | ----------- |
| `wcf\event\user\UserCreated` | Fired after a user has been created, provides the user and the builder. |
| `wcf\event\user\UserUpdated` | Fired after a user has been updated, provides the updated user and the builder. |
| `wcf\event\user\UserDeleted` | Fired after a user has been deleted. |

All commands that modify a user, such as `BanUser` or `AddUserToGroups`, use `UpdateUser` internally and therefore fire `UserUpdated`.
The builder exposes the changes, `getUserOptions()`, `getGroupIDs()` and `getLanguageIDs()` return `null` if the respective data has not been changed.
The user prior to the update is available through `$event->builder->getExistingObject()`.

```php
EventHandler::getInstance()->register(
    \wcf\event\user\UserUpdated::class,
    static function (\wcf\event\user\UserUpdated $event) {
        if ($event->builder->getGroupIDs() === null) {
            return;
        }

        // The user groups have been changed.
    }
);
```

### Legacy Events of `UserProfile`

The legacy events `getAvatar` and `isAccessible` of `wcf\data\user\UserProfile` have been removed in favor of PSR-14 events.

```php
// Previously
final class FooUserProfileListener implements IParameterizedEventListener
{
    public function execute($eventObj, $className, $eventName, array &$parameters)
    {
        if ($eventName === 'getAvatar') {
            $parameters['avatar'] = new FooAvatar($eventObj->getDecoratedObject());
        } elseif ($eventName === 'isAccessible' && $parameters['name'] === 'fooPrivacySetting') {
            $parameters['result'] = FooPrivacy::isAccessible($eventObj->userID, $parameters['userID']);
        }
    }
}

// Since 6.3
EventHandler::getInstance()->register(
    \wcf\event\user\UserAvatarLoading::class,
    static function (\wcf\event\user\UserAvatarLoading $event) {
        $event->setAvatar(new FooAvatar($event->user));
    }
);

EventHandler::getInstance()->register(
    \wcf\event\user\UserPrivacySettingChecking::class,
    static function (\wcf\event\user\UserPrivacySettingChecking $event) {
        if ($event->name === 'fooPrivacySetting') {
            $event->setAccessible(FooPrivacy::isAccessible($event->user->userID, $event->viewerUserID));
        }
    }
);
```

## Permissions and Profile Data of Users

The permission checks for the administration of users are available as methods of `wcf\data\user\User`, which are used by the interactions, the RPC endpoints and the forms:

- `isManageable(bool $allowSelf = false)` returns `true` if all user groups of the user are accessible to the active user and, unless `$allowSelf` is set, the user is not the active user.
- `canEnable()`, `canConfirmEmail()`, `canBan()`, `canDisableAvatar()`, `canDisableCoverPhoto()`, `canDisableSignature()`, `canSendNewPassword()`, `canDisconnectThirdPartyLogin()`, `canDisableMultifactor()`, `canResendActivationMail()`, `canDelete()`, `canExportGdpr()` and `canMail()` check the permission for the respective action.

The result of `canConfirmEmail()` can be modified through the PSR-14 event `wcf\event\user\UserEmailConfirmationChecking`.
Do not confuse this method with the existing `canEmailConfirm()`, which checks whether the user can confirm the email address themselves.

The avatar, the rank, the user title, the online status, the special trophies and the privacy settings are also available on `User` through `getAvatar()`, `getRank()`, `getUserTitle()`, `isOnline()`, `getSpecialTrophies()` and `isAccessible()`, it is no longer necessary to create a `UserProfile` for these.
The data required for these methods is loaded for all users of the same collection at once (`wcf\data\user\UserCollection`).
The corresponding methods of `UserProfile` remain available.
The constants `UserProfile::ACCESS_*` are aliases of the new constants `User::ACCESS_*`.

## ACP User Add and Edit Form

`wcf\acp\form\UserAddForm` and `wcf\acp\form\UserEditForm` have been migrated to the form builder and are based on `AbstractDatabaseObjectBuilderForm` using `UserBuilder`.
All properties representing the form values and all template events of the `userAdd` template except for `contentHeaderNavigation` have been removed.
The options to ban a user, to disable the avatar, cover photo and signature of a user, to disconnect a third party login and to disable the multi-factor authentication have been moved to the interactions on the edit page.

Additional form fields can be added through the `createForm` event of `UserAddForm`, which is inherited by `UserEditForm`.
The values are written into the builder using `saveValueCallback()` and read from the user using `loadValueCallback()`.

```php
final class FooUserAddFormListener implements IParameterizedEventListener
{
    public function execute($eventObj, $className, $eventName, array &$parameters)
    {
        $eventObj->form->getNodeById('general')->appendChild(
            BooleanFormField::create('fooEnabled')
                ->label('wcf.acp.user.fooEnabled')
                ->saveValueCallback(static function (UserBuilder $builder, BooleanFormField $field) {
                    $builder->setCustomProperty('fooEnabled', $field->getSaveValue());
                })
                ->loadValueCallback(static function (User $user, BooleanFormField $field) {
                    $field->value($user->fooEnabled);
                })
        );
    }
}
```

```xml
<eventlistener name="fooUserAddForm">
	<environment>admin</environment>
	<eventclassname>wcf\acp\form\UserAddForm</eventclassname>
	<eventname>createForm</eventname>
	<listenerclassname>wcf\system\event\listener\FooUserAddFormListener</listenerclassname>
	<inherit>1</inherit>
</eventlistener>
```

The form consists of the tab menu `userTabs` with the tabs `generalTab`, `profileTab`, `settingsTab` and `signatureTab`.
The general data is contained in the form container `general`.
Data that is stored in other tables can be saved using the `UserCreated` and `UserUpdated` events.

`wcf\form\RegisterForm` and `wcf\form\SettingsForm` have also been migrated to the form builder and are now final.
The template events `generalFields`, `honeyPotFields` and `sections` of the `register` template and `languageFields`, `styleFields`, `trophyFields` and `sections` of the `settings` template have been removed.

## User List

The user list in the ACP (`wcf\acp\page\UserListPage`) has been migrated to a [grid view](../../php/api/grid_views.md) (`wcf\system\gridView\admin\UserGridView`) and is now final.
The bulk actions of the user list are provided as [bulk interactions](../../php/api/interactions.md#bulk-interactions) instead of the clipboard.
The grid view, the interactions and the bulk interactions can be extended through the events `wcf\event\gridView\admin\UserGridViewInitialized`, `wcf\event\interaction\admin\UserInteractionCollecting` and `wcf\event\interaction\bulk\admin\UserBulkInteractionCollecting`.

```php
EventHandler::getInstance()->register(
    \wcf\event\gridView\admin\UserGridViewInitialized::class,
    static function (\wcf\event\gridView\admin\UserGridViewInitialized $event) {
        $event->gridView->addColumnAfter(
            GridViewColumn::for('fooCount')
                ->label('wcf.acp.user.fooCount')
                ->renderer(new NumberColumnRenderer())
                ->sortable()
                ->hidden(),
            'lastActivityTime'
        );
        $event->gridView->addAvailableFilters([
            new BooleanFilter('fooEnabled', 'wcf.acp.user.fooEnabled'),
        ]);
    }
);

EventHandler::getInstance()->register(
    \wcf\event\interaction\bulk\admin\UserBulkInteractionCollecting::class,
    static function (\wcf\event\interaction\bulk\admin\UserBulkInteractionCollecting $event) {
        $event->provider->addInteraction(
            new BulkLinkInteraction('foo', FooForm::class, 'wcf.acp.user.foo')
        );
    }
);
```

The user search in the ACP (`wcf\acp\form\UserSearchForm`) and in the frontend (`wcf\form\UserSearchForm`) has been removed in favor of the filters of the user list and of the members list.
Links to a filtered user list can be generated using the `filters` parameter, e.g. `UserList?filters[banned]=1`.
The object type definition `com.woltlab.wcf.condition.userSearch` is deprecated and its object types are no longer used, use the `UserGridViewInitialized` event to add custom filters instead.

The forms to assign users to groups, to export email addresses, to merge users and to revert content changes have been replaced by dialogs of the bulk interactions.

## User Profile Header in the ACP

The edit page of a user in the ACP shows the profile header of the user (`wcf\system\view\user\profile\AdminUserProfileHeaderView`), which provides the interactions of the user.
The header fires the existing events `wcf\event\user\profile\UserProfileStatItemCollecting` and `wcf\event\user\profile\UserProfileHeaderSearchContentLinkCollecting`, which means that their listeners are also executed in the ACP.
Links of stat items must be absolute, e.g. `$user->getLink() . '#foo'` instead of `#foo`.
Stat items created with `UserProfileStatItem::forButton()` are rendered as buttons in the ACP as well, previously they were shown as plain text.

## User Stat Items

The stat items collected by the PSR-14 event `wcf\event\user\profile\UserProfileStatItemCollecting` are no longer limited to the user profile header, they are also shown in the user card and in the sidebar of messages.
The new property `$context` of the event contains the location in which the items are displayed as a value of the enum `wcf\system\view\user\profile\UserStatContext`:

- `UserStatContext::ProfileHeader`, the header of the user profile in the frontend and in the ACP
- `UserStatContext::UserCard`, the user card shown when hovering a username
- `UserStatContext::MessageSidebar`, the sidebar of messages

The method `isMessageSidebar()` of the event returns `true` if the items are displayed in the sidebar of messages.
The default items of the reactions received, the activity points and the trophy points respect the options `MESSAGE_SIDEBAR_ENABLE_LIKES_RECEIVED`, `MESSAGE_SIDEBAR_ENABLE_ACTIVITY_POINTS` and `MESSAGE_SIDEBAR_ENABLE_TROPHY_POINTS` in the sidebar of messages, the trophy points are not shown in the user profile header.
Listeners that add items should check the context, because the space in the user card and in the sidebar of messages is limited:

```php
EventHandler::getInstance()->register(
    \wcf\event\user\profile\UserProfileStatItemCollecting::class,
    static function (\wcf\event\user\profile\UserProfileStatItemCollecting $event) {
        if ($event->isMessageSidebar() || !$event->user->exampleCounter) {
            return;
        }

        $event->register(\wcf\system\view\user\profile\UserProfileStatItem::forLink(
            WCF::getLanguage()->get('phrase.exampleCounter'),
            StringUtil::formatNumeric($event->user->exampleCounter),
            LinkHandler::getInstance()->getControllerLink(
                \example\page\ExampleListPage::class,
                ['object' => $event->user]
            )
        ));
    }
);
```

The items of a user are returned by `UserProfile::getStatItems()`, which accepts either a `UserStatContext` or its string value and fires the event only once per user and context.
The template `__userStatItems` renders the items, see [Templates](templates.md#user-stat-items).

## User Options

The user options have been migrated to [form options](../../php/api/form_builder/form_options.md), which provide the input field, the formatted output, the database column and the filter of an option.
`wcf\data\user\option\UserOption` no longer extends `wcf\data\option\Option`.

### Package Installation Plugin

The value of `<optiontype>` in the [userOption PIP](../../package/pip/user-option.md) is the id of a form option.
The legacy option types `aboutMe`, `message`, `multiSelect`, `URL` and `labeledUrl` are converted automatically, the fields `outputclass`, `enableoptions`, `contentpattern` and `messageObjectType` as well as arbitrary additional fields are ignored.
Values of `checkboxes` options, including the default value, are separated by commas instead of newlines.

The new option type `socialMedia` replaces `labeledUrl` and plain text options that contain the profile name on a social media platform:

```xml
<!-- Previously -->
<option name="exampleMastodon">
	<categoryname>profile.contact</categoryname>
	<optiontype>text</optiontype>
	<validationpattern>^$|^[A-Za-z0-9_]+$</validationpattern>
	<outputclass>wcf\system\option\user\ExampleMastodonUserOptionOutput</outputclass>
	<visible>15</visible>
	<editable>3</editable>
</option>

<!-- Since 6.3 -->
<option name="exampleMastodon">
	<categoryname>profile.contact</categoryname>
	<optiontype>socialMedia</optiontype>
	<profileurlpattern>https://mastodon.social/@%s</profileurlpattern>
	<profilenamepattern>^[A-Za-z0-9_]+$</profilenamepattern>
	<visible>15</visible>
	<editable>3</editable>
</option>
```

Existing user options are converted during the upgrade to 6.3.

### Custom Option Types

Custom option types (`wcf\system\option\IOptionType`) and output classes (`wcf\system\option\user\IUserOptionOutput`) are no longer used for user options, options with an unknown type are treated as `text` options.
Custom types must be implemented as a form option (`wcf\system\form\option\IFormOption`) and registered through the `wcf\event\form\option\FormOptionCollecting` event.
The column of the option in `wcf1_user_option_value` is created based on `IFormOption::getDatabaseTableColumn()`.

The new method `IFormOption::matchesFilterValue()` must be implemented by form options that do not extend `AbstractFormOption`.

### Formatted Values

The output classes have been replaced by `UserOption::getFormattedValue()`, `wcf\data\user\option\ViewableUserOption` is deprecated.

```php
// Previously
$option = new ViewableUserOption($userOption);
$option->setOptionValue($userProfile->getDecoratedObject());
$output = $option->optionValue;

// Since 6.3
$output = $userProfile->getFormattedUserOption('foo');
// or
$output = $userOption->getFormattedValue($user->getUserOption('foo'), $user);
```

`UserProfile::getFormattedUserOption()` returns an empty string if the option has no value or is not visible to the active user, while `UserOption::getFormattedValue()` does not check the visibility.

### Visibility and Editability

`UserOption::setUser()` has been removed, the user is passed to `isVisible()` and `isEditable()` instead.
This avoids side effects caused by modifying the shared option objects of the cache.

```php
// Previously
$userOption->setUser($user);
if ($userOption->isVisible()) {
    // …
}

// Since 6.3
if ($userOption->isVisible($user)) {
    // …
}
```

### Forms and Lists

`wcf\system\option\user\UserOptionHandler`, `wcf\acp\form\UserOptionListForm` and the templates `userOptionFieldList` and `userProfileOptionFieldList` have been removed.
The following traits provide the building blocks to integrate user options:

- `wcf\system\option\user\TUserOptionsByCategory` returns the options of a category tree grouped by the subcategories (`getUserOptionsByCategory()`) and the title of a category (`getUserOptionCategoryTitle()`).
- `wcf\system\form\option\user\TUserOptionFormFields` creates form containers and form fields for user options in forms based on `AbstractDatabaseObjectBuilderForm` using `UserBuilder`.
- `wcf\system\option\user\TJoinUserOptionValues` joins the values of the user options to a database object list of users.

```php
final class FooForm extends AbstractDatabaseObjectBuilderForm
{
    use TUserOptionFormFields;

    /**
     * @var array<string, UserOption[]>
     */
    private array $options;

    #[\Override]
    public function readParameters(): void
    {
        parent::readParameters();

        $this->formObject = new User(WCF::getUser()->userID);
        $this->options = $this->getUserOptionsByCategory(
            'settings.foo',
            static fn(UserOption $option) => $option->validateOptions()
                && $option->validatePermissions()
                && $option->isEditable()
        );
    }

    #[\Override]
    protected function createForm(): void
    {
        parent::createForm();

        $this->form->appendChildren($this->getUserOptionFormContainers($this->options));
    }

    #[\Override]
    protected function getDatabaseObjectBuilder(): UserBuilder
    {
        return UserBuilder::forUpdate($this->formObject);
    }

    #[\Override]
    protected function getCommand(DatabaseObjectBuilder $builder): callable
    {
        return new UpdateUser($builder);
    }
}
```

### Builders and Commands

`UserOptionAction` and `UserOptionEditor` are deprecated in favor of `wcf\data\user\option\UserOptionBuilder` and the commands `CreateUserOption`, `UpdateUserOption` and `DeleteOption` in the `wcf\command\user\option` namespace.
`UserOptionCategoryAction` and `UserOptionCategoryEditor` are deprecated in favor of `wcf\data\user\option\category\UserOptionCategoryBuilder` and the commands `CreateUserOptionCategory` and `UpdateUserOptionCategory`, which fire the events `UserOptionCategoryCreated` and `UserOptionCategoryUpdated`.

The titles of user option categories are stored in the localized storage, use `UserOptionCategory::getTitle()` instead of the language item `wcf.user.option.category.{categoryName}`.
The descriptions of user option categories are no longer displayed.

### Filters

User options of the `profile` category tree are automatically available as filters, which replace the user search and the `com.woltlab.wcf.userOptions` conditions:

- the filters of the user list in the ACP, which also provides a hidden column for each option,
- the filters of the members list for options that are `searchable` and visible to other users than the owner,
- the [object filters](../../php/api/object_filters.md) of ads, notices, automatic user group assignments, trophies and the bulk processing of users (`wcf\system\object\filter\user\UserOptionObjectFilter`).

No additional code is required, the filter is provided by the form option of the user option.

## Grid View Column Visibility

Grid views can allow users to select the visible columns, see [Column Visibility](../../php/api/grid_views.md#column-visibility).
`AbstractGridViewPage` reads the selected columns from the `columns` parameter into the new property `$columns`, which may conflict with an existing property of the same name in a subclass.

## Conditions of Ads, Notices, User Group Assignments and Trophies

The conditions of ads, notices, automatic user group assignments and trophies have been migrated from the legacy condition system to [object filters](../../php/api/object_filters.md).
The configured filters are stored as JSON in the new `conditions` column of `wcf1_ad`, `wcf1_notice`, `wcf1_user_group_assignment` and `wcf1_trophy` instead of `wcf1_condition`.

The object type definitions `com.woltlab.wcf.condition.ad`, `com.woltlab.wcf.condition.notice`, `com.woltlab.wcf.condition.userGroupAssignment` and `com.woltlab.wcf.condition.trophy` are deprecated and only kept for the migration of existing conditions, object types of these definitions are no longer evaluated.
The conditions of boxes are not affected, see [User Bulk Processing](#user-bulk-processing) for the conditions of the bulk processing of users.

### Registering Filters

Filters are registered through a PSR-14 event of the respective builder instead of an object type:

| Legacy Object Type Definition | Event | Accepted Filters |
|-------------------------------|-------|------------------|
| `com.woltlab.wcf.condition.ad` | `wcf\event\ad\AdObjectFilterCollecting` | `IObjectFilter` |
| `com.woltlab.wcf.condition.notice` | `wcf\event\notice\NoticeObjectFilterCollecting` | `IObjectFilter` |
| `com.woltlab.wcf.condition.userGroupAssignment` | `wcf\event\user\group\assignment\UserGroupAssignmentObjectFilterCollecting` | `IObjectListFilter` |
| `com.woltlab.wcf.condition.trophy` | `wcf\event\trophy\TrophyObjectFilterCollecting` | `IObjectListFilter` |

```php
EventHandler::getInstance()->register(
    \wcf\event\notice\NoticeObjectFilterCollecting::class,
    static function (\wcf\event\notice\NoticeObjectFilterCollecting $event) {
        $event->register(new \foo\system\object\filter\BarObjectFilter());
        $event->register(new \wcf\system\object\filter\user\UserIntegerPropertyObjectFilter('fooPoints', 'foo.user.condition.fooPoints'));
    }
);
```

Legacy conditions based on `wcf\system\condition\UserIntegerPropertyCondition` are replaced by `wcf\system\object\filter\user\UserIntegerPropertyObjectFilter`, custom conditions require a custom filter, see [Object Filters](../../php/api/object_filters.md#base-classes).

The following legacy condition classes are deprecated:

| Legacy Condition | Replacement |
|------------------|-------------|
| `wcf\system\condition\DaysOfWeekCondition` | `wcf\system\object\filter\user\DaysOfWeekObjectFilter` |
| `wcf\system\condition\TimeCondition` | `wcf\system\object\filter\user\TimeRangeObjectFilter` |
| `wcf\system\condition\UserBirthdayCondition` | `wcf\system\object\filter\user\UserBirthdayObjectFilter` |
| `wcf\system\condition\UserMobileBrowserCondition` | `wcf\system\object\filter\user\UserMobileBrowserObjectFilter` |
| `wcf\system\condition\page\MultiPageCondition` | `wcf\system\object\filter\RequestedPageObjectFilter`, `wcf\system\object\filter\NotRequestedPageObjectFilter` |

### Evaluating Filters

`Ad::getConditions()`, `Notice::getConditions()`, `UserGroupAssignment::getConditions()` and `Trophy::getConditions()` are deprecated, the filters are evaluated by the builders instead:

- `AdObjectFilterBuilder::testUser()` and `NoticeObjectFilterBuilder::testUser()` return whether a user matches the filters of an ad or a notice.
- `UserGroupAssignmentObjectFilterBuilder::testUser()` and `UserGroupAssignmentObjectFilterBuilder::applyFilters()` test a single user or add the filters to a `UserList`.
- `TrophyObjectFilterBuilder::applyFilters()` adds the filters of a trophy to a `UserList`.

The builders are located in the `wcf\system\object\filter\builder` namespace.
`ObjectListFilterHandler::applyFilters()` returns whether any of the stored filters has been applied.

### Migrating Existing Conditions

Packages that provided conditions must migrate the existing conditions during the update using `wcf\system\object\filter\migration\LegacyConditionMigration`.
The migration converts the conditions of a legacy object type definition into filters, appends them to the filters already stored in the `conditions` column of the object and deletes the converted conditions from `wcf1_condition`.

The converters are indexed by the class name of the legacy condition and receive the unserialized condition data and the object type of the condition.
A converter returns a list of pairs that consist of the identifier of the filter and its serialized value, a condition can be converted into multiple filters.
Conditions that cannot be represented by a filter must return `null`, exceptions thrown by a converter are treated the same way.
The legacy condition classes are not loaded during the migration, therefore they can be deleted in the same update.

The update of WoltLab Suite Core converts the conditions provided by the core and disables all objects with conditions that it cannot convert, because evaluating only a part of their conditions would match more users than intended.
The objects are enabled again once the updates of the other packages have converted all remaining conditions.
Objects that were already disabled before the update are not enabled.

`LegacyConditionMigration::getUserIntegerPropertyConverter()` provides a converter for conditions of `UserIntegerPropertyCondition` with the given property names that are migrated to `UserIntegerPropertyObjectFilter`.
It also converts the exclusive bounds of the legacy condition into the inclusive bounds of the filter.

```php title="files/acp/update_com.example.foo_6.3_conditions.php"
<?php

use foo\system\condition\BarCondition;
use wcf\data\object\type\ObjectType;
use wcf\system\condition\UserIntegerPropertyCondition;
use wcf\system\object\filter\migration\LegacyConditionMigration;

$converters = [
    UserIntegerPropertyCondition::class => LegacyConditionMigration::getUserIntegerPropertyConverter([
        'fooPoints',
    ]),
    BarCondition::class => static function (array $data, ObjectType $objectType): ?array {
        if (!isset($data['barIDs']) || !\is_array($data['barIDs']) || $data['barIDs'] === []) {
            return null;
        }

        return [[
            'com.example.foo.bar',
            \implode(',', \array_map(static fn($barID) => (int)$barID, $data['barIDs'])),
        ]];
    },
];

foreach ([
    ['com.woltlab.wcf.condition.notice', 'wcf1_notice', 'noticeID'],
    ['com.woltlab.wcf.condition.ad', 'wcf1_ad', 'adID'],
    ['com.woltlab.wcf.condition.userGroupAssignment', 'wcf1_user_group_assignment', 'assignmentID'],
    ['com.woltlab.wcf.condition.trophy', 'wcf1_trophy', 'trophyID'],
] as [$definitionName, $tableName, $idColumn]) {
    new LegacyConditionMigration($definitionName, $tableName, $idColumn)->migrate($converters);
}
```

The migration must run before the `objectType` package installation plugin removes the legacy object types, because deleting the object types also deletes their conditions:

```xml title="package.xml"
<instructions type="update" fromversion="1.0.*">
    <instruction type="script" run="standalone">acp/update_com.example.foo_6.3_conditions.php</instruction>
    <instruction type="objectType" />
    <!-- … -->
</instructions>
```

The legacy object types are then removed through the `<delete>` section of the `objectType.xml`:

```xml title="objectType.xml"
<delete>
    <type name="com.example.foo.bar">
        <definitionname>com.woltlab.wcf.condition.notice</definitionname>
    </type>
</delete>
```

## User Bulk Processing

The bulk processing of users in the ACP uses [object filters](../../php/api/object_filters.md) and the form builder.
Submitting the form no longer executes the action, it opens a page that shows the number of affected users and requires a confirmation.
At least one filter is required.

`wcf\acp\form\UserBulkProcessingForm` extends `wcf\form\AbstractFormBuilderForm` instead of `wcf\acp\form\AbstractBulkProcessingForm`, which is still available for the bulk processing of other objects.

### Conditions

Object types of the definition `com.woltlab.wcf.bulkProcessing.user.condition` are no longer evaluated, the definition is deprecated.
Register the filters through the event `wcf\event\user\bulk\processing\UserBulkProcessingObjectFilterCollecting` instead, which accepts filters implementing `IObjectListFilter`:

```php
EventHandler::getInstance()->register(
    \wcf\event\user\bulk\processing\UserBulkProcessingObjectFilterCollecting::class,
    static function (\wcf\event\user\bulk\processing\UserBulkProcessingObjectFilterCollecting $event) {
        $event->register(new \wcf\system\object\filter\user\UserIntegerPropertyObjectFilter('fooPoints', 'foo.user.condition.fooPoints'));
    }
);
```

The conditions are not stored, therefore no migration of existing conditions is required.
Delete the obsolete object types using the `<delete>` instruction of the `objectType` PIP.

### Actions

Actions are still registered as object types of the definition `com.woltlab.wcf.bulkProcessing.user.action`.
Actions with additional parameters should implement `wcf\system\bulk\processing\IFormBuilderBulkProcessingAction`, which provides the parameters as form nodes:

```php
final class FooUserBulkProcessingAction extends AbstractUserBulkProcessingAction implements IFormBuilderBulkProcessingAction
{
    private int $amount = 0;

    #[\Override]
    public function getFormNodes(): array
    {
        return [
            IntegerFormField::create('fooAmount')
                ->label('foo.acp.user.bulkProcessing.amount')
                ->required(),
        ];
    }

    #[\Override]
    public function readFormData(IFormDocument $form): void
    {
        $this->amount = $form->getFormField('fooAmount')->getSaveValue();
    }

    #[\Override]
    public function canRunInWorker(): bool
    {
        return true;
    }

    #[\Override]
    public function getAdditionalParameters(): array
    {
        return ['amount' => $this->amount];
    }

    #[\Override]
    public function loadAdditionalParameters(array $data): void
    {
        $this->amount = $data['amount'];
    }

    #[\Override]
    public function executeAction(DatabaseObjectList $objectList)
    {
        // …
    }
}
```

Actions that only implement `IBulkProcessingAction` are still supported, the output of `getHTML()` is embedded into the form.
`executeAction()` can be called multiple times for a single job, each call receives a part of the affected users.

`IBulkProcessingAction::getWorkerLimit()` returns the number of objects that are processed by a single request of the worker, `AbstractBulkProcessingAction` returns `100`.
Actions whose method `isAvailable()` returns `false` are no longer offered, this also applies to the bulk processing of other objects.

`AbstractUserGroupsUserBulkProcessingAction::executeUserAction()` receives a `wcf\data\user\User` instead of a `wcf\data\user\UserEditor`.
`wcf\system\bulk\processing\user\AbstractUserBulkProcessingAction::addAccessibleUsersCondition()` limits the user list to the users whose user groups are accessible for the active user.

## Trophies

### Builders and Commands

`wcf\data\trophy\TrophyEditor` and the `create`, `update` and `delete` actions of `wcf\data\trophy\TrophyAction` are deprecated, trophies are created and modified through the [database object builder](../../php/database-object-builder.md) `wcf\data\trophy\TrophyBuilder` and the commands `CreateTrophy`, `UpdateTrophy` and `DeleteTrophy` in the `wcf\command\trophy` namespace.
The commands fire the PSR-14 events `TrophyCreated`, `TrophyUpdated` and `TrophyDeleted` in the `wcf\event\trophy` namespace.
`UpdateTrophy` updates the trophy points and the special trophies of the users if the disabled state of the trophy changes, `DeleteTrophy` also deletes the awarded trophies and the image of the trophy.

```php
// Previously
$action = new TrophyAction([], 'create', [
    'data' => [
        'title' => 'Foo',
        'categoryID' => $categoryID,
        'type' => Trophy::TYPE_BADGE,
        'iconName' => 'trophy;false',
        'iconColor' => 'rgba(255, 255, 255, 1)',
        'badgeColor' => 'rgba(50, 92, 132, 1)',
    ],
]);
$trophy = $action->executeAction()['returnValues'];

// Since 6.3
$trophy = (new CreateTrophy(
    TrophyBuilder::forCreate()
        ->setTitle([L10nStorage::MONOLINGUAL => 'Foo'])
        ->setCategoryID($categoryID)
        ->setType(Trophy::TYPE_BADGE)
        ->setBadge('trophy;false', 'rgba(255, 255, 255, 1)', 'rgba(50, 92, 132, 1)')
))();
```

### Title and Description

The title and the description of trophies are stored in the localized storage (`wcf1_trophy_l10n`) instead of language items.
The columns `title` and `description` of `wcf1_trophy` and the language items `wcf.user.trophy.title{trophyID}` and `wcf.user.trophy.description{trophyID}` have been removed.
Use `Trophy::getTitle()` and `Trophy::getDescription()` to output the values and `Trophy::getL10nValues()` to read the values of all languages.
`wcf\data\trophy\I18nTrophyList` has been replaced by `wcf\data\trophy\L10nTrophyList`, which provides the localized title and description as the columns `title` and `description` for sorting.

### Images

The images of image trophies are stored through the file upload system using the object type `com.woltlab.wcf.trophy.image`.
The column `iconFile` of `wcf1_trophy` has been replaced by `iconFileID`, use `Trophy::getIconPath()` to output the image or `Trophy::getIconFile()` to access the file.
The images are no longer stored in `images/trophy/` and the image upload of `TrophyAction` (`IUploadAction`) has been removed.

### Conditions

The conditions of trophies that are awarded automatically have been migrated to object filters, see [Conditions of Ads, Notices, User Group Assignments and Trophies](#conditions-of-ads-notices-user-group-assignments-and-trophies).
The configured filters are provided by `wcf\system\object\filter\builder\TrophyObjectFilterBuilder`, an empty list of filters is stored as `null`.
The trophies are awarded and revoked by applying the filters to a `UserList`, therefore `wcf\event\trophy\TrophyObjectFilterCollecting` only accepts filters implementing `wcf\system\object\filter\IObjectListFilter`.
A trophy without any active filters matches no users.

The legacy conditions of trophies that are not awarded automatically were never evaluated and are deleted during the update of WoltLab Suite Core.

## Smilies

### Builders and Commands

`wcf\data\smiley\SmileyEditor` and `wcf\data\smiley\SmileyAction` are deprecated, smilies are created and modified through the [database object builder](../../php/database-object-builder.md) `wcf\data\smiley\SmileyBuilder` and the commands `CreateSmiley`, `UpdateSmiley`, `DeleteSmiley` and `SetSmileyShowOrder` in the `wcf\command\smiley` namespace.
The commands fire the PSR-14 events `SmileyCreated`, `SmileyUpdated`, `SmileyDeleting` and `SmileyDeleted` in the `wcf\event\smiley` namespace.

```php
// Previously
$action = new SmileyAction([], 'create', [
    'data' => [
        'smileyTitle' => 'Foo',
        'smileyCode' => ':foo:',
        'aliases' => ":bar:\n:baz:",
        'smileyPath' => 'images/smilies/foo.png',
        'packageID' => $packageID,
    ],
]);
$smiley = $action->executeAction()['returnValues'];

// Since 6.3
$smiley = (new CreateSmiley(
    SmileyBuilder::forCreate()
        ->setPackageID($packageID)
        ->setSmileyTitle([L10nStorage::MONOLINGUAL => 'Foo'])
        ->setSmileyCode(':foo:')
        ->setAliases([':bar:', ':baz:'])
        ->setSmileyPath('images/smilies/foo.png')
))();
```

`setImageFile()` and `setImageFile2x()` move an existing file, such as an upload, into the directory of the smilies and set the matching path.

### Title

The title of smilies is stored in the localized storage (`wcf1_smiley_l10n`) instead of language items.
The column `smileyTitle` of `wcf1_smiley` and the language items `wcf.smiley.title{smileyID}` have been removed.
Use `Smiley::getTitle()` to output the title and `Smiley::getL10nValues()` to read the values of all languages.
`wcf\data\smiley\I18nSmileyList` has been replaced by `wcf\data\smiley\L10nSmileyList`, which provides the localized title as the column `smileyTitle` for sorting.

Smilies that are delivered by a package using the name of a language item as their title remain linked to it, see the [smiley PIP](../../package/pip/smiley.md).

## Polls

Polls are no longer bound to a content object, they are standalone objects that are embedded into messages through the `[poll=ID][/poll]` BBCode.
A standalone poll has no object type (`objectTypeID` is `NULL`) and is owned by the user who created it (`userID` and `username`).
The editor offers a button to create a poll or to select a previously created one if the `poll` BBCode is available and the user has the permission `user.poll.canCreatePoll`, no changes are required for messages that use `WysiwygFormContainer` or `shared_wysiwyg`.

The polls that are bound to a content object (`IPollContainer`, `IPollObject`, `PollManager`, `IPollHandler`, `WysiwygPollFormContainer`) are deprecated but remain functional, see [Migrating Legacy Polls](#migrating-legacy-polls).

### Migrating Legacy Polls

Packages that provide polls bound to their content should convert the existing polls into standalone polls that are embedded at the beginning of the message.
`wcf\system\poll\LegacyPollConverter` converts a poll and is intended to be called from the rebuild data worker of the content:

- `LegacyPollConverter::convert()` turns the poll into a standalone poll owned by the given user and stores the given ACL values.
- `LegacyPollConverter::createSnapshot()` evaluates the access to the content for each user group and returns the ACL values as a `PollAclSnapshot`.
- `LegacyPollConverter::prependEmbed()` prepends the `[poll]` BBCode to the message, for messages in HTML and in BBCode.

The two callbacks of `createSnapshot()` receive the group IDs that represent the members of a user group and whether these are the guests.
Guests are represented by the groups "Everyone" and "Guests", registered users by "Everyone" and "Users" and the members of any other group by "Everyone", "Users" and the group itself.
The "Everyone" group is always denied and guests can never vote.
User-specific permissions and temporary states of the content, such as being disabled, are not reflected, the author keeps access to the poll through `Poll::canManage()`.

```php
private function convertLegacyPoll(Example $example, ExampleBuilder $builder): string
{
    if ($example->pollID === null) {
        return $example->message;
    }

    $builder->setPollID(null);

    $poll = new Poll($example->pollID);
    if ($poll->isNil()) {
        return $example->message;
    }

    // The poll is already standalone if a previous run failed after its conversion.
    if (!$poll->isStandalone()) {
        LegacyPollConverter::convert(
            $poll,
            $example->userID,
            $example->username,
            LegacyPollConverter::createSnapshot(
                static fn(array $groupIDs, bool $isGuest) => /* Can the groups read the content? */,
                static fn(array $groupIDs) => (bool)(UserGroupPermissionCacheBuilder::getInstance()->getData($groupIDs)['user.foo.canVotePoll'] ?? false),
            )
        );
    }

    return LegacyPollConverter::prependEmbed($example->message, $poll->pollID, $example->enableHtml === 1);
}
```

The returned message must be processed by `HtmlInputProcessor` afterwards to update the embedded objects of the message.

## Form Builder

The markup of form builder forms has been changed to improve their accessibility, see [the template migration](templates.md#form-builder-markup) for details.

### Label Target and ARIA Attributes

`AbstractFormField` and `AbstractFormFieldDecorator` provide the new methods `getLabelTarget()`, `isGroup()`, and `getAriaAttributes()`.

`getLabelTarget()` returns the id of the element that the label of the field refers to, which is the prefixed id of the field by default.
Fields that consist of multiple elements have to override it and return `null`, which renders the field as a group that is labelled by the label of the field.
Fields whose labelled element has a different id have to return the id of that element:

```php
final class FooFormField extends AbstractFormField
{
    #[\Override]
    public function getLabelTarget(): ?string
    {
        return $this->getPrefixedId() . '_button';
    }
}
```

`getAriaAttributes()` returns the attributes `aria-required`, `aria-invalid`, `aria-errormessage`, and `aria-describedby` that link the labelled element to the errors and the description of the field.
For groups, only `aria-describedby` is returned, because the other attributes are not supported by `role="group"`, and the attributes are output on the field container.
`TAttributeFormField::getFieldAttributes()` includes these attributes if the field element is the label target.

### Changed Defaults

- The default number of rows of `MultilineTextFormField` has been reduced from `10` to `5`.
- `FormContainer` uses the CSS class `formSection` instead of `section`.
- `RatingFormField` is rendered as native radio buttons and uses the data handler module `WoltLabSuite/Core/Form/Builder/Field/RadioButton`.

### Single Selection Fields

`SingleSelectionFormField` has been deprecated in favor of two dedicated fields that share the new base class `AbstractSingleSelectFormField`:

- `SelectFormField` renders a `<select>` element.
- `FilterableSelectFormField` renders a list of radio buttons that can be filtered by the user and replaces `SingleSelectionFormField::filterable()`.

Both fields represent an empty selection as `null` and offer a “No Selection” option unless a default value is set through `defaultValue()`.
`FilterableSelectFormField` also omits this option for required fields.
Artificial options with the key `''` that represent no selection and calls to `nullable()` are no longer necessary.

```php
// Previously
SingleSelectionFormField::create('categoryID')
    ->options($categories)
    ->filterable()
    ->nullable();

// Now
FilterableSelectFormField::create('categoryID')
    ->choices($categories);
```

`SortOrderFormField` and `ShowOrderFormField` extend `AbstractSingleSelectFormField` instead of `SingleSelectionFormField`.

### Options of Selection Fields

`ISelectionFormField::options()` has been deprecated, because it output string labels as HTML and silently replaced every label that looked like a phrase name, including version numbers like `1.0.0`, with that phrase.
It is replaced by two methods that encode by default:

- `choices()` accepts the same options as `options()`, without `$labelLanguageItems`, except that a callable must be a `\Closure`.
  Array and string callables have to be converted, e.g. `[$this, 'getCategoryOptions']` into `$this->getCategoryOptions(...)`; an array is always treated as data.
  Strings, integers, floats, and objects implementing `__toString()` or `ITitledObject` are plain text and encoded by the field.
  Only `wcf\util\HtmlString` labels are output as they are.
  Labels are never resolved as phrases.
- `phraseChoices()` accepts a flat array of values mapped to phrase names and outputs the resolved phrases as HTML.
  A label that is no phrase name causes an `\InvalidArgumentException`.

```php
// Previously
SelectFormField::create('sortOrder')
    ->options([
        'ASC' => 'wcf.global.sortOrder.ascending',
        'DESC' => 'wcf.global.sortOrder.descending',
    ]);

// Now
SelectFormField::create('sortOrder')
    ->phraseChoices([
        'ASC' => 'wcf.global.sortOrder.ascending',
        'DESC' => 'wcf.global.sortOrder.descending',
    ]);
```

Dynamic text that was encoded by the caller must be passed unencoded, otherwise it is encoded twice:

```php
// Previously
$field->options(\array_map(StringUtil::encodeHTML(...), $filenames));

// Now
$field->choices($filenames);
```

Labels with intentional markup and phrases in lists with other labels have to be wrapped in `HtmlString::fromSafeHtml()`, which makes the caller responsible for the safety of the markup:

```php
$field->choices([
    0 => HtmlString::fromSafeHtml(WCF::getLanguage()->get('foo.bar.file.none')),
    1 => HtmlString::fromSafeHtml('<span class="badge">' . StringUtil::encodeHTML($title) . '</span>'),
    2 => $filename,
]);
```

Nested options keep their array shape with the entries `depth`, `label`, `value`, and `isSelectable`, so `options($options, true)` becomes `choices($options, true)`, with the labels following the same rules.
Calls with `$labelLanguageItems = false` become `choices()` as well; their string labels are encoded from now on.
`HtmlString` labels passed to the deprecated `options()` are no longer encoded a second time.

`getOptions()` and `getNestedOptions()` still return the labels as HTML, which templates output with `{unsafe:…}`.

`choices()` and `phraseChoices()` have been added to `ISelectionFormField`.
Classes that implement the interface without using `TSelectionFormField` have to implement both methods.

Overrides of `options()` are not invoked by `choices()` and `phraseChoices()`.
Fields that adjust their options, like `ShowOrderFormField` prepending its first position option, have to override the protected `applyOptions()` instead, which validates and stores the options and is called exactly once by each of the three methods:

```php
#[\Override]
protected function applyOptions(array|\Traversable $options, bool $nestedOptions, \Closure $normalizeLabel): void
{
    parent::applyOptions($options, $nestedOptions, $normalizeLabel);

    // Adjust `$this->options` and `$this->nestedOptions` here.
}
```

### Labels, Descriptions, and Suffixes

`label()` and `description()` of `IFormElement`, `suffix()` of `ISuffixedFormField`, and `PagesFormField::invertedLabel()` accept a `wcf\util\HtmlString` in addition to a phrase name.
The result is HTML in both cases:

- A string is a phrase name and is resolved as before, the phrase is trusted HTML.
  A string that is no phrase name is still used as it is.
- An `HtmlString` is used as it is and never resolved as a phrase, even if it looks like a phrase name.
  Passing `$variables` together with an `HtmlString` causes an `\InvalidArgumentException`.

Plain text, like titles entered by administrators, must be wrapped in `HtmlString::fromText()`, which encodes it.
`HtmlString::fromSafeHtml()` is meant for intentional markup and makes the caller responsible for its safety.
Callers that encoded plain text with `StringUtil::encodeHTML()` should switch to `HtmlString::fromText()`, because an encoded string is still resolved as a phrase if it looks like a phrase name:

```php
// Previously
$field->label(StringUtil::encodeHTML($option->getTitle()));

// Now
$field->label(HtmlString::fromText($option->getTitle()));
```

Markup built in code is passed with `HtmlString::fromSafeHtml()`, every value embedded in it has to be encoded:

```php
$field->description(HtmlString::fromSafeHtml(
    '<a href="' . StringUtil::encodeHTML($link) . '">' . StringUtil::encodeHTML($title) . '</a>'
));
```

`getLabel()`, `getDescription()`, and `getSuffix()` still return HTML.

The type of the first parameter has been widened from `?string` to `HtmlString|string|null` in `IFormElement`, `TFormElement`, `ISuffixedFormField`, `TSuffixedFormField`, and `AbstractFormFieldDecorator`.
Classes that override `label()`, `description()`, or `suffix()`, or that implement these interfaces without using the traits, have to widen the parameter type as well.

### Labels of View Filters

The label of a view filter, which is the `$languageItem` passed to `wcf\system\view\filter\AbstractFilter`, is either a phrase name or plain text and is treated as text, both in the filter dialog and in the label of an active filter.
Previously, the filter dialog output it as HTML, while the active filter showed it as text, so neither plain text nor phrases with markup were shown correctly in both places.
The filters of the core label their form field with the text returned by `getLabel()`, subclasses that override `getFormField()` should do the same:

```php
// Previously
return TextFormField::create($this->id)
    ->label($this->languageItem);

// Now
return TextFormField::create($this->id)
    ->label(HtmlString::fromText($this->getLabel()));
```

Markup and entities in the phrase of a filter label are shown literally in the filter dialog from now on, as they already were in the label of an active filter.
This also applies to the label of a grid view column that `GridViewColumn::filter()` passes to a filter given as a class name, the label of the column itself is still HTML.

### Labels of Select Filters

The option labels passed to `wcf\system\view\filter\SelectFilter` and `wcf\system\view\filter\MultipleSelectFilter` are plain text and encoded by the filter.
Previously, string labels were output as HTML in the filter dialog, while the same labels were shown as text in the filter pill.
Callers that encoded the labels must pass them unencoded, otherwise they are encoded twice, and overrides of `getFormField()` that only encoded the labels can be removed:

```php
// Previously
new class($titles, 'fooID', 'foo.bar.title', labelLanguageItems: false) extends SelectFilter {
    #[\Override]
    public function getFormField(): SelectFormField
    {
        return SelectFormField::create($this->id)
            ->label($this->languageItem)
            ->options(\array_map(StringUtil::encodeHTML(...), $this->options), false, false);
    }
};

// Now
new SelectFilter($titles, 'fooID', 'foo.bar.title', labelLanguageItems: false);
```

`$labelLanguageItems` of `SelectFilter` and `MultipleSelectFilter` keeps its meaning.
If it is `true`, which is the default, string labels that are phrase names are resolved as phrases, which may contain HTML, and all other labels are text.
If it is `false`, every label is text, even if it looks like a phrase name; this is recommended for labels with content entered by users or administrators.

`wcf\system\view\filter\CategoryFilter` treats the category titles as text as well, a title that looks like a phrase name is no longer resolved a second time.

## Multiple Labels per Label Group

Label groups have a new setting `maxSelection` that limits the number of labels of the group that can be assigned to a single object.
The default value `1` keeps the previous behavior.

Content types have to opt in to support more than one label per label group, because the label ids are no longer guaranteed to be a single value per group.
To opt in, the label object handler implements the marker interface `wcf\system\label\object\IMultipleLabelsObjectHandler`.
For all other content types, `maxSelection` is ignored and only a single label can be selected per group.

```php
final class FooLabelObjectHandler extends AbstractLabelObjectHandler implements IMultipleLabelsObjectHandler
{
    protected $objectType = 'com.example.foo';
}
```

`AbstractLabelObjectHandler::getMaxSelection(ViewableLabelGroup $labelGroup)` and `LabelHandler::getMaxSelection(ViewableLabelGroup $labelGroup, string $objectType)` return the number of labels of a group that can be selected for the content type.

The label ids of opted-in content types are passed as `groupID => labelID` or `groupID => list<labelID>`:

- `ILabelObjectHandler::validateLabelIDs()` accepts a list of label ids per group and reports the new error `tooMany` if more labels than allowed are selected.
- `LabelHandler::setLabels()` and `LabelHandler::replaceLabels()` accept lists of label ids per group in addition to flat lists of label ids.
- `LabelHandler::flattenLabelIDs()` converts the label ids grouped by label group into a flat list of label ids.
- `LabelFormField::createFields()` sets the maximum number of labels automatically.
  Label form fields that are created individually have to call `maxSelection()`, e.g. `->maxSelection(FooLabelObjectHandler::getInstance()->getMaxSelection($labelGroup))`.
  If more than one label can be selected, the value of the field is a list of label ids, use `LabelFormField::getSelectedLabelIDs()` to read the selected labels in both cases.

```php
LabelFormField::create('labelIDs' . $labelGroup->groupID)
    ->objectProperty('labelIDs')
    ->objectType('com.example.foo')
    ->labelGroup($labelGroup)
    ->maxSelection(FooLabelObjectHandler::getInstance()->getMaxSelection($labelGroup))
    ->saveValueCallback(static function (FooBuilder $builder, LabelFormField $field) {
        foreach ($field->getSelectedLabelIDs() as $labelID) {
            $builder->setLabelID($labelID);
        }
    });
```

Code that relies on a single label per group has to be updated before opting in, in particular:

- casting the value of a label form field to an integer, e.g. `(int)$field->getSaveValue()`,
- maps of the assigned labels indexed by the label group id, e.g. `$labels[$label->groupID] = $label`,
- modification log entries that pair the old and the new label of a group; log added and removed labels individually instead.

Label filters, including `wcf\system\view\filter\LabelFilter`, remain limited to a single label per group.
Objects with several labels of a group are found through each of their labels.

`LabelFormField` now respects a `loadValueCallback()`, if set, instead of always loading the assigned labels itself.

## Language Cache

`wcf\system\cache\eager\LanguageCache::getCache()` returns plain arrays instead of a `LanguageCacheData` object, which allows the OPcache to keep the cache in shared memory.
The `Language` and `LanguageCategory` objects are created on demand by `wcf\system\language\LanguageFactory`, which remains the API to access languages and language categories.

## Right-to-Left Languages

Right-to-left languages are no longer supported, the page direction is always `ltr`.

The phrase `wcf.global.pageDirection` is no longer shipped and language packages no longer need to provide it.
It continues to resolve to `ltr` for every language, even when a language package still ships `rtl`.
Code reading the phrase or `wcf\data\language\Language::getPageDirection()` keeps working, but should stop relying on it.

`wcf\system\form\builder\field\RatingFormField::getRatings()` always returns the ratings in ascending order.

Styles are no longer compiled into a right-to-left variant, `style/style-<styleID>-rtl.css` and `acp/style/style-rtl.css` are no longer generated.
Rules in styles and packages that target `html[dir="rtl"]` no longer match and can be removed.

## Replacing the Source of a File

`wcf\command\file\ReplaceFileSource` deletes the WebP variant and all thumbnails of the file when the new source has a different file hash, because they no longer match its content.
With `$regenerateThumbnails = true`, the default, the deleted files are generated again immediately.
With `false`, the file is left without them until the caller generates them, e.g. with the same steps as the `GenerateThumbnails` endpoint, or the file rebuild worker runs.
References to the deleted thumbnails must tolerate this, e.g. through a foreign key with `ON DELETE SET NULL` like `wcf1_attachment.thumbnailID`; `adoptThumbnail()` is called for the new thumbnails as usual.

Callers that only strip metadata or convert the format pass the new parameter `visuallyIdentical: true` to keep the derived files, as `FileProcessor::stripExif()` and `ReplaceWithWebpVariant` do.

## Ownership of Pending Uploads

The ownership of files that are uploaded but not yet bound to their object is tracked through the [uploader token](../../php/api/file_uploads.md#uploader-token).
File processors opt in through `IFileProcessor::usesUploaderToken()`, processors that do not opt in keep the [behaviour of WoltLab Suite 6.2](../../php/api/file_uploads.md#legacy-behaviour).

### Migrating a File Processor

1. Return `true` from `usesUploaderToken()`.
2. Remove the session variables that grant the uploader access to a file, the token replaces them.
3. Return `false` from `canDelete()` and `canDownload()` for files that are not bound to an object, instead of `true` or the result of a session check.
4. Call `UploaderToken::release()` wherever a file is bound outside `FileProcessorFormField`: in `adopt()` and in custom save logic, commands or RPC endpoints.
   Files that are not released are deleted 7 days after their upload, see [Pruning Pending Files](../../php/api/file_uploads.md#pruning-pending-files).
5. Hand a file that `adopt()` replaces over to the uploader with `UploaderToken::store()`, unless the server deletes it.

Forms that use `FileProcessorFormField` need no changes, unless they bind a file of a field that is hidden by its dependencies, see [`FileProcessorFormField`](../../php/api/form_builder/form_fields.md#uploader-token).

```php
// Previously
#[\Override]
public function adopt(File $file, array $context): void
{
    $example = $this->getExampleByContext($context);
    if ($example === null) {
        WCF::getSession()->register(\sprintf(self::SESSION_VARIABLE, $file->fileID), \TIME_NOW);
        WCF::getSession()->update();

        return;
    }

    new SetExampleCoverPhoto($example, $file)();

    if ($example->coverPhotoFileID !== null) {
        WCF::getSession()->register(\sprintf(self::SESSION_VARIABLE, $example->coverPhotoFileID), \TIME_NOW);
        WCF::getSession()->update();
    }
}

#[\Override]
public function canDelete(File $file): bool
{
    $example = $this->getExampleByFile($file);
    if ($example === null) {
        return WCF::getSession()->getVar(\sprintf(self::SESSION_VARIABLE, $file->fileID)) !== null;
    }

    return $example->canEdit();
}

// Since 6.3
#[\Override]
public function adopt(File $file, array $context): void
{
    $example = $this->getExampleByContext($context);
    if ($example === null) {
        // The file is bound when the form is saved.
        return;
    }

    new SetExampleCoverPhoto($example, $file)();

    UploaderToken::release([$file->fileID]);

    $uploaderToken = UploaderToken::fromContext($context);
    if ($uploaderToken !== null && $example->coverPhotoFileID !== null) {
        $previousFile = new File($example->coverPhotoFileID);
        if ($previousFile->fileID !== 0) {
            UploaderToken::store($previousFile, $uploaderToken);
        }
    }
}

#[\Override]
public function canDelete(File $file): bool
{
    $example = $this->getExampleByFile($file);
    if ($example === null) {
        return false;
    }

    return $example->canEdit();
}

#[\Override]
public function usesUploaderToken(): bool
{
    return true;
}
```

`canDownload()` changes the same way as `canDelete()`, and the session variables are no longer unregistered in `delete()`.

### File Processors of WoltLab Suite Core

The file processors of WoltLab Suite Core that accept uploads use the uploader token: attachments, media, avatars, cover photos, trophy images, rank images, reaction type icons and contact form attachments.
This affects code that uses these processors:

- Scripts that change the context of a `<woltlab-core-file-upload>` element must keep the token, an upload without it is rejected, see [Keeping the Uploader Token](../../php/api/file_uploads.md#keeping-the-uploader-token).
  Elements rendered through `FileProcessor::getHtmlElement()` receive the token automatically.
- Calls of `deleteFile()` for a pending file must pass the token, see [Deleting a File](../../php/api/file_uploads.md#deleting-a-file).
- Avatars, cover photos and contact form attachments no longer grant the uploader access to a pending file through the session, and the temporary attachments of guests can no longer be deleted by anyone but their uploader.

## Style Preview Images

Styles no longer have a preview image, the style changer in the page footer is a dropdown that lists the names of the available styles.
The columns `image` and `image2x` of `wcf1_style` have been removed together with `Style::getPreviewImage()`, `Style::getPreviewImage2x()` and the constants `Style::PREVIEW_IMAGE_MAX_HEIGHT` and `Style::PREVIEW_IMAGE_MAX_WIDTH`.
The existing preview images are deleted during the upgrade.

The elements `<image>` and `<image2x>` of the `style.xml` are ignored when a style is imported and are no longer written when a style is exported.
Style packages can remove them together with the referenced image files.

## Suggested Packages

The new element [`<suggestedpackages>`](../../package/package-xml.md#suggestedpackages) of the `package.xml` lists packages that are useful alongside a package.
Suggested packages are not shipped with the package.
After the installation, the suggested packages that can be installed from the configured package servers are offered for installation, the administrator may skip this step.
Packages that are not available or cannot be installed are not listed.
Package servers can provide the same element inside the `<version>` of a package.

```xml title="package.xml"
<suggestedpackages>
	<suggestedpackage>com.example.bar</suggestedpackage>
</suggestedpackages>
```

[`<optionalpackages>`](../../package/package-xml.md#optionalpackages) is deprecated, use `<suggestedpackages>` instead.
Optional packages continue to work unchanged.
WoltLab Suite 6.2 ignores `<suggestedpackages>`, so the element can also be used in packages that still support it.

## User Notifications

`wcf\system\user\notification\UserNotificationHandler` creates and deletes notifications through `wcf\data\user\notification\UserNotificationBuilder` and the commands `CreateUserNotifications`, `CreateStackableUserNotifications` and `DeleteUserNotifications` in `wcf\command\user\notification` instead of `wcf\data\user\notification\UserNotificationAction`.
Event listeners for the `initializeAction` and `finalizeAction` events of `UserNotificationAction` are no longer executed for the actions `createDefault`, `createStackable` and `delete`.
The user menu and the notification list use RPC endpoints instead of the actions `getNotificationData`, `markAsConfirmed` and `markAllAsConfirmed`, so listeners for those actions are no longer executed either.

Listeners that process newly created notifications listen to the `createdNotification` event of `UserNotificationHandler` instead.
Its parameter `notifications` holds the same data as the return value of the former actions, keyed by the id of the recipient, and `recipients` holds the recipients:

```php
/** @var array<int, array{isNew: bool, object: \wcf\data\user\notification\UserNotification}> $notifications */
$notifications = $parameters['notifications'];
```

## BBCodes

### Builders and Commands

`wcf\data\bbcode\BBCodeEditor` and `wcf\data\bbcode\BBCodeAction` are deprecated, BBCodes are created and modified through the [database object builder](../../php/database-object-builder.md) `wcf\data\bbcode\BBCodeBuilder` and the commands `CreateBBCode`, `UpdateBBCode` and `DeleteBBCode` in the `wcf\command\bbcode` namespace.
The commands fire the PSR-14 events `BBCodeCreated`, `BBCodeUpdated`, `BBCodeDeleting` and `BBCodeDeleted` in the `wcf\event\bbcode` namespace.

Event listeners for the `initializeAction` and `finalizeAction` events of `BBCodeAction` are no longer executed when BBCodes are created, updated or deleted in the ACP.
Conversely, the deprecated methods `BBCodeAction::create()`, `BBCodeAction::update()` and `BBCodeAction::delete()` do not fire the new events.

```php
$bbcode = (new CreateBBCode(
    BBCodeBuilder::forCreate()
        ->setPackageID($packageID)
        ->setBbcodeTag('foo')
        ->setHtmlOpen('span')
        ->setHtmlClose('span')
        ->setShowButton(true)
        ->setButtonLabel([L10nStorage::MONOLINGUAL => 'Foo'])
        ->setWysiwygIcon('star;false')
        ->setAttributes([
            [
                'attributeHtml' => 'data-foo="%s"',
                'validationPattern' => '^\d+$',
                'required' => true,
                'useText' => false,
            ],
        ])
))();
```

`setAttributes()` replaces all existing attributes of the BBCode.

### Button Label

The button label of BBCodes is stored in the localized storage (`wcf1_bbcode_l10n`) instead of language items.
The column `buttonLabel` of `wcf1_bbcode` and the language items `wcf.editor.button.button{bbcodeID}` have been removed.
Use `BBCode::getButtonLabel()` to output the label and `BBCode::getL10nValues()` to read the values of all languages.

BBCodes that are delivered by a package using the name of a language item as their button label remain linked to it, see the [BBCode PIP](../../package/pip/bbcode.md).

### Base Class

`wcf\data\bbcode\BBCode` extends `wcf\data\CollectionDatabaseObject` and no longer extends `wcf\data\ProcessibleDatabaseObject`.
`BBCode::getProcessor()` is still available and behaves as before.

### Forms

`wcf\acp\form\BBCodeAddForm` and `wcf\acp\form\BBCodeEditForm` are based on `AbstractDatabaseObjectBuilderForm`.
Form fields that are added through the `createForm` event must write their value into the builder using `saveValueCallback()`, otherwise the value is not saved.
Use `loadValueCallback()` if the value cannot be read from the object property of the same name.

## BBCode Media Providers

The ACP creates, updates and deletes media providers through `wcf\data\bbcode\media\provider\BBCodeMediaProviderBuilder` and the commands `CreateBBCodeMediaProvider`, `UpdateBBCodeMediaProvider` and `DeleteBBCodeMediaProvider` in `wcf\command\bbcode\media\provider` instead of `wcf\data\bbcode\media\provider\BBCodeMediaProviderAction`.
Event listeners for the `initializeAction` and `finalizeAction` events of `BBCodeMediaProviderAction` are no longer executed for the actions `create`, `update` and `delete`, use the PSR-14 events `BBCodeMediaProviderCreated`, `BBCodeMediaProviderUpdated`, `BBCodeMediaProviderDeleting` and `BBCodeMediaProviderDeleted` in `wcf\event\bbcode\media\provider` instead.
Listeners for the action `toggle` are no longer executed either, use the events `BBCodeMediaProviderEnabled` and `BBCodeMediaProviderDisabled` in the same namespace instead.
Conversely, the deprecated methods `BBCodeMediaProviderAction::create()`, `BBCodeMediaProviderAction::update()` and `BBCodeMediaProviderAction::delete()` do not fire the new events.

`wcf\acp\form\BBCodeMediaProviderAddForm` and `wcf\acp\form\BBCodeMediaProviderEditForm` are based on `AbstractDatabaseObjectBuilderForm`.
Form fields that are added through the `createForm` event must write their value into the builder using `saveValueCallback()`, otherwise the value is not saved.
Use `loadValueCallback()` if the value cannot be read from the object property of the same name.

## Package Servers

Package servers are created, updated and deleted through `wcf\data\package\update\server\PackageUpdateServerBuilder` and the commands `CreatePackageUpdateServer`, `UpdatePackageUpdateServer` and `DeletePackageUpdateServer` in `wcf\command\package\update\server` instead of `wcf\data\package\update\server\PackageUpdateServerAction`.
This includes the forms used to enter the license data.
Event listeners for the `initializeAction` and `finalizeAction` events of `PackageUpdateServerAction` are no longer executed for the actions `create`, `update` and `delete`, use the PSR-14 events `PackageUpdateServerCreated`, `PackageUpdateServerUpdated`, `PackageUpdateServerDeleting` and `PackageUpdateServerDeleted` in `wcf\event\package\update\server` instead.
Conversely, the deprecated methods `PackageUpdateServerAction::create()`, `PackageUpdateServerAction::update()` and `PackageUpdateServerAction::delete()` do not fire the new events.

`wcf\acp\form\PackageUpdateServerAddForm` and `wcf\acp\form\PackageUpdateServerEditForm` are based on `AbstractDatabaseObjectBuilderForm`.
Form fields that are added through the `createForm` event must write their value into the builder using `saveValueCallback()`, otherwise the value is not saved.
Use `loadValueCallback()` if the value cannot be read from the object property of the same name.

## Package Search, Installation and Update

The ACP uses RPC endpoints instead of `wcf\data\package\update\PackageUpdateAction`:

| Action | Endpoint |
|---|---|
| `search` | `GET /core/packages/search` |
| `refreshDatabase` | `POST /core/packages/refresh` |
| `prepareInstallation` | `POST /core/packages/prepare` with the `action` `install` |
| `prepareUpdate` | `POST /core/packages/prepare` with the `action` `update` |

Event listeners for the `initializeAction`, `validateAction` and `finalizeAction` events of `PackageUpdateAction` are no longer executed for these actions.
Use `wcf\system\package\InstallablePackageResolver::search()` to search for installable packages in PHP.

Permanently storing the credentials for a package server that rejected a download requires the permission `admin.configuration.package.canEditServer`.
This also applies to the deprecated actions `prepareInstallation` and `prepareUpdate`.

`wcf\system\package\PackageUpdateDispatcher::getPackageUpdateVersions()` throws `wcf\system\package\exception\UnknownPackage`, a child class of `SystemException`, if the package is not available.
`wcf\system\package\PackageInstallationScheduler::buildPackageInstallationStack()` throws a `NamedUserException` instead of a `SystemException` if the download of a package fails or if the package does not contain valid installation instructions.

The templates used by these actions are no longer ACP templates, their names are prefixed with `shared_`.
Template listeners for the event `headColumns` of `packageSearchResultList` must use the template name `shared_packageSearchResultList` and the environment `user` instead of `admin`.

## Object Types

`wcf\data\object\type\ObjectTypeAction` and `wcf\data\object\type\ObjectTypeEditor` are deprecated.
Object types that are managed at runtime, instead of through the `objectType` PIP, are created, updated and deleted through the [database object builder](../../php/database-object-builder.md) `wcf\data\object\type\ObjectTypeBuilder` and the commands `CreateObjectType`, `UpdateObjectType` and `DeleteObjectType` in the `wcf\command\object\type` namespace:

```php
$objectType = new CreateObjectType(
    ObjectTypeBuilder::forCreate()
        ->setDefinitionID($definitionID)
        ->setPackageID($packageID)
        ->setObjectType('com.example.foo.bar')
        ->setClassName(FooCategoryType::class)
        ->setAdditionalData(['foo' => 'bar'])
)();
```

`setAdditionalData()` expects an array, the value must not be serialized.

Changes become visible in `wcf\data\object\type\ObjectTypeCache` with the next request.
Call `ObjectTypeCache::getInstance()->reload()` if the object types must be read again within the same request.

Event listeners for the `initializeAction` and `finalizeAction` events of `ObjectTypeAction` are no longer executed for the actions `create`, `update` and `delete`. There is no replacement, the commands do not fire any events.

## Templates

Customized templates are created, updated and deleted through `wcf\data\template\TemplateBuilder` and the commands `CreateTemplate`, `UpdateTemplate` and `DeleteTemplate` in `wcf\command\template` instead of `wcf\data\template\TemplateAction` and `wcf\data\template\TemplateEditor`.
The commands also take care of the template file and the compiled templates.
Do not use `TemplateBuilder::delete()` directly, it does not delete the template file.

Default templates are managed by the package system only.
`TemplateBuilder`, the commands and the deprecated classes `TemplateAction` and `TemplateEditor` throw an exception instead of modifying, moving or deleting the file of a template that does not belong to a template group, or if the name of the template or the folder of its template group would lead to a default template.
Use `Template::getCustomizedPath()` instead of `Template::getPath()` whenever the file of a customized template is modified.
`wcf\data\template\group\TemplateGroupEditor::update()` throws an exception if the folder of a template group is changed to a folder that is not located below the `templates` folder or to a name without a trailing slash.

Event listeners for the `initializeAction` and `finalizeAction` events of `TemplateAction` are no longer executed for the actions `create`, `update` and `delete`, use the PSR-14 events `TemplateCreated`, `TemplateUpdated`, `TemplateDeleting` and `TemplateDeleted` in `wcf\event\template` instead.
Conversely, the deprecated methods `TemplateAction::create()`, `TemplateAction::update()` and `TemplateAction::delete()` do not fire the new events.

`wcf\acp\form\TemplateAddForm` and `wcf\acp\form\TemplateEditForm` are based on `AbstractDatabaseObjectBuilderForm`.
Form fields that are added through the `createForm` event must write their value into the builder using `saveValueCallback()`, otherwise the value is not saved.
Use `loadValueCallback()` if the value cannot be read from the object property of the same name.

## HTML Output Processing

`wcf\system\html\output\node\HtmlOutputNodeNormalizer::normalize()` expects a `\DOMDocument` instead of a `\DOMXPath` instance.
