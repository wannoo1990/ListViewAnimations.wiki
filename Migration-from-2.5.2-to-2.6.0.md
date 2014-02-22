Version 2.6.0 brought some changes with it. To be able to successfully compile and run your application using the new version, you must:

* Fix your import statements. Some restructuring has been done, and the main package name is now **com.nhaarman.listviewanimations**. Also, do not forget to update any references to `DynamicListView` in your xml files.

* `AnimateDismissAdapter` does take type parameters anymore. Simply remove them: `AnimateDismissAdapter<String> myAnimateDismissAdapter;` becomes `AnimateDismissAdapter myAnimateDismissAdapter;`

* `SwipeDismissAdapter` and `ContextualUndoAdapter` now enforce a `DeleteItemCallback` to be passed in the constructor. `setDeleteItemCallback(DeleteItemCallback)` has been removed.