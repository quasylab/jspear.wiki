This interface specifying system's configurations has the following methods:

* **getDataState**, which returns the data state of the configuration.

* **setDataState**, which returns a new configuration obtained from the current one by replacing the data state with a given one.

* **sampleNext**, which returns one configuration chosen probabilistically among those that can be reached from the current one through one computation step.

* **apply**, which is a default method that returns a new configuration obtained from the current one by applying a given function to the data state.