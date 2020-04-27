## NoHarmony Model and Behavior management methods

Those variables should be used in the `NoHarmonyLoad()` to be effective, putting them anywhere else might bring unwanted behaviors.


* `AddModel<ModelToAdd>()` : this method sets a task that will add a new behavior of the type `ModelToAdd` to the game. If a model of the same time is already present, it will skip the task and add a warning to the logfile.


* `RemoveModel<ModelToRemove>()` : this method removes all the occurrences of `ModelToRemove` that are already loaded into the model list. Note that if a model that must be removed is added after NoHarmony in the load order, this task can't remove it.


* `ReplaceModel<ModelToAdd,ModelToRemove>(TaskMode)` : this method replace the `ModelToRemove` with the `ModelToAdd` in the game. `TaskMode` is an `enum` that gives you more control on how NoHarmony will proceed. `Add` and `Remove`shouldn't be used and will make the task skipped, use the dedicated methods if you want to Add or Remove a model.

> `Replace` is the default mode, it will look for `ModelToRemove` and literally replace it with `ModelToAdd`. If more than one model of the type `ModelToRemove` are in the model list, only the first found will be replaced. If `ModelToRemove` isn't found, nothing is done and a warning is added to the log.

> `ReplaceOrAdd` works the same way than Replace, but it perform a `AddModel<ModelToAdd>()` task if `ModelToRemove` haven't been found.

> `RemoveAndAdd` work like a `RemoveModel` task followed by an `AddModel` task, removing all the instances of `ModelToRemove` before adding a single `ModelToAdd`. If no ModelToRemove had been found of if a ModelToAdd was already in the game, you will be notified in the logfile.


* `AddBehavior<BehaviorToAdd>()` : this method sets a task that will add a new behavior of the type `BehaviorToAdd` to the game and sets the listeners for it to work. If a behavior of the same time is already present, it will skip the task and add a warning to the logfile.


* `ReplaceBehavior<BehaviorToAdd,BehaviorToRemove>(TaskMode)` : .