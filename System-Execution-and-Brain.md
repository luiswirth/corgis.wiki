`SPECS` dispatches system in a manner that any system which does NOT have any conflicting `SystemData` can be run in parallel. Systems have conflicting data as soon as one system needs mutable access and another systems needs any access too. 

This has important implication for the brain management (performance critical part).

It is important to separate perception system into multiple parts, because they mutate the storage and that they can collect data concurrently. This also means having multiple storages for different types of perceptions.
The brain thinking (neural network execution) is done in it's own system.
For the decision part it doesn't matter that much, because it only reads the data (no mutation) and therefor the systems can always be run concurrently.