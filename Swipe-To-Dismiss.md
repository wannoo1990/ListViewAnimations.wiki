### Swipe-To-Dismiss

To add Swipe-To-Dismiss functionality to your `ListView`s, you'll need to follow these steps:

* Create a new `SwipeDismissAdapter`, providing your `BaseAdapter` and a `OnDismissCallback`;
* Set your `ListView` to the newly created `SwipeDismissAdapter`;
* Set your `SwipeDismissAdapter` to the `ListView`.

Example:

    // Somewhere in your adapter creation code
    SwipeDismissAdapter adapter = new SwipeDismissAdapter(mAdapter, this);
    adapter.setAbsListView(mListView);
    mListView.setAdapter(adapter);

    // Your OnDismissCallback
    @Override
    public void onDismiss(AbsListView listView, int[] reverseSortedPositions) {
        for (int position : reverseSortedPositions) {
            mAdapter.remove(position);
        }
    }

### Contextual Undo
You can let your users undo a row dismissal by using the `ContextualUndoAdapter`:

* Create a new `ContextualUndoAdapter`, providing your `BaseAdapter`, a layout resource id to show as a undo view, and a view resource id which acts as the undo button.
* Set your `ListView` to the newly created `ContextualUndoAdapter`;
* Set your `ContextualUndoAdapter` to the `ListView`.
* Set a `DeleteItemCallback` to the `ContextualUndoAdapter`.

Example:

    // Somewhere in your adapter creation code
    ContextualUndoAdapter adapter = new ContextualUndoAdapter(mAdapter, R.layout.undo_row, R.id.undo_row_undobutton);
    adapter.setAbsListView(mListView);
    mListView.setAdapter(adapter);
    adapter.setDeleteItemCallback(this);

    // Your DeleteItemCallback
    @Override    
    public void deleteItem(int position) {
        mAdapter.remove(position);
        mAdapter.notifyDataSetChanged();
    }

### Contextual Undo With Timed Delete
You can also provide auto delete after a given time. This works the same as above, instead you provide an int which serves as the delay in ms before deletion.

Example:

    ContextualUndoAdapter adapter = new ContextualUndoAdapter(mAdapter, R.layout.undo_row, R.id.undo_row_undobutton, 3000);

### Contextual Undo With Timed Delete And Count Down
If you want to show how long the user has before the dismissed item is automatically deleted, you can provide another two parameters to the `ContextualUndoAdapter`s constructor. The first is a resource id referring to a `TextView` which will show current status, the second is a `CountDownFormatter`.

Example:

    ContextualUndoAdapter adapter = new ContextualUndoAdapter(mAdapter, R.layout.undo_row, R.id.undo_row_undobutton, 3000, R.id.undo_row_texttv, new MyCountDownFormatter());

    private class CountDownFormatter implements CountDownFormatter {

		@Override
		public String getCountDownString(long millisUntilFinished) {
			int seconds = (int) Math.ceil((millisUntilFinished / 1000.0));

			if (seconds > 0) {
				return getResources().getQuantityString(R.plurals.countdown_seconds, seconds, seconds);
			}
			return getString(R.string.countdown_dismissing);
		}
	}